# Production Go-Live & Cutover Testing Checklist

End-to-end launch runbook and verification checklist for cutting over from the legacy standalone **Ronya** deployment to **2monke / Artpack**, in execution order:

1. Pre-deploy code & schema gate
2. Production Postgres bootstrap + Ronya → 2monke migration (`std_vronyakat` moved onto the platform)
3. Second Stripe account (Account B under the platform owner's legal entity) + payments/refunds verification
4. Production env, lockouts, auth/OAuth, multi-tenant isolation, custom domain cutover, async infra, and real mobile devices

> **Related**:
> - `docs/stripe-platform-setup-and-owned-studio.md` — Account A / Account B Stripe setup and platform-owned studio mode
> - `docs/access-control-matrix.md` — authoritative permissions across Anonymous / Customer / Artist / Admin
> - `docs/host-route-policy-and-enforcement.md` — platform root vs. studio subdomain / custom domain boundaries
> - `docs/vercel-serverless-hardening.md` — QStash offload, Postgres pool (`max: 5`), and cache invalidation

---

## 0. Pre-Deploy Automated Gate

Run before cutting over (reconcile any pending branch work and uncommitted changes first):

- [ ] **Types & production build:** `yarn tsc --noEmit && yarn build`
- [ ] **Bundle, import cycles & handbook:** `yarn check:bundle && yarn quality:cycles && yarn handbook:check`
- [ ] **Migration helper & schema parity spec:** `yarn test:unit tests/int/ronya-migration.int.spec.ts tests/int/platform-owned-stripe-studio.int.spec.ts`
- [ ] **Stripe fee & tax sandbox probes:** `yarn test:int:sandbox`
- [ ] **Core E2E smoke against a prod build:** `yarn test:e2e:prod` covering `full-process`, `auth`, `artist-onboarding`, `shop`, `tipping`, `studio-visibility`, and `studios-hub-and-admin-access`

---

## 1. Production DB Bootstrap & Ronya → 2monke Migration

1. **Apply Payload schema migrations** on production Postgres (never use `PAYLOAD_DB_PUSH=true` in production):
   ```bash
   yarn migrate
   ```
   Confirm all migrations through `20261211_191500_add_artist_waitlist` apply cleanly.

2. **Bootstrap platform admin & platform legal pages:**
   ```bash
   INITIAL_ADMIN_EMAIL=... INITIAL_ADMIN_PASSWORD=... yarn init:admin
   ```
   Log into `/admin` as the platform admin and populate the platform-level `TermsOfService` and `PrivacyPolicy` globals (served on the platform root domain).

3. **Dry-run the Ronya migration first** (confirm row counts, zero missing S3 objects, and clean rollback):
   ```bash
   yarn migrate:ronya:dry -- --sync-s3 --platform-owned-stripe --fresh-stripe-account
   ```
   Add `--custom-domain vronyakat.com` when ready to route `vronyakat.com` to 2monke.

4. **Run the live migration** with the exact same flags:
   ```bash
   yarn migrate:ronya:live -- --sync-s3 --platform-owned-stripe --fresh-stripe-account
   ```
   - Confirm `S3_PRIVATE_BUCKET` is configured and distinct from `NEXT_PUBLIC_S3_BUCKET` so `customer-references`, `digital-assets`, and `raw-media` land in the private bucket.
   - Always pass `--fresh-stripe-account` on the **first** live run (re-runs skip existing customer/product rows and do not clear stale Account A IDs retroactively).

5. **Verify migrated studio data immediately:**
   - [ ] `std_vronyakat` has `use_platform_stripe_account = true`, `stripe_account_id = NULL`, `stripe_charges_enabled = true`, `stripe_payouts_enabled = true`, `profile_status = 'published'`, `currency = 'EUR'`.
   - [ ] All migrated `customers.stripe_i_d`, `products.stripe_i_d`, and `products.stripe_price_i_d` are `NULL`.
   - [ ] All migrated `products.price_net_cents` equal `products.price` (0% platform fee for platform-owned mode).
   - [ ] Vronyakat storefront `/`, `/prices` (all 4 `commissionPricing` blocks + Customs gallery + `commissionReviews`), `/shop`, `/queue`, `/tos`, and `/privacy-policy` render with zero 403/404 CloudFront asset errors.
   - [ ] A migrated Ronya customer can log in with their existing password (PBKDF2 salt/hash preserved), view past orders, and download digital files (`/api/files/[id]`) and commission deliverables (`/api/deliverables/[id]`), while direct S3 URLs to private objects are denied.
   - [ ] Artist login (`veronikavestes@gmail.com`) enters `/admin` with `roles: ['artist']` (not `admin`) and is scoped exclusively to `std_vronyakat`.

---

## 2. Second Stripe Account (Account B) & Payments Verification

Follow `docs/stripe-platform-setup-and-owned-studio.md`:

- [ ] **Create Account B** from the Stripe Dashboard account switcher (**+ Create account**) under the same self-employment legal entity, tax ID, and bank account. Leave Account A open (~120 days) for legacy Ronya refunds/disputes.
- [ ] **Configure Account B Dashboard:**
  - Public business details, statement descriptor, support email, ToS/Privacy URLs.
  - **Stripe Connect** Platform Profile (destination charges, `fees_collector: "application"`, `losses_collector: "application"`, Accounts v2, Connect onboarding branding).
  - **Stripe Tax** enabled (origin address, default tax category, VAT registration if applicable).
  - **Two webhook endpoints** both pointing to `https://<prod-domain>/api/stripe/webhooks`:
    1. **Your account** (`STRIPE_WEBHOOK_SECRET`): `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed`, `charge.refunded`.
    2. **Connected accounts** (`STRIPE_CONNECT_WEBHOOK_SECRET`): `account.updated` (verified by `src/lib/stripe/webhook-signature.ts`).
- [ ] **Configure Account B env vars in production:**
  - `STRIPE_SECRET_KEY=sk_live_...`
  - `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...`
  - `STRIPE_WEBHOOK_SECRET=whsec_...`
  - `STRIPE_CONNECT_WEBHOOK_SECRET=whsec_...`
  - `STRIPE_IS_TEST_KEY` unset or `false` (`src/payload.config.ts`)
- [ ] **Platform-owned studio (`std_vronyakat`) payment pass** (Account B Test Mode first, then one small live payment + full refund):
  - Admin → Payouts displays the green **Platform Stripe Account** direct-settlement card (no "Connect Stripe" CTA).
  - Complete 1 **commission checkout**, 1 **shop checkout** (single item + bundle), and 1 **tip checkout** — including with a **migrated Ronya customer** (confirms fresh `cus_...` creation on Account B without `No such customer`).
  - Confirm in Stripe Dashboard: direct charge on Account B, **no `transfer_data`**, **no `application_fee`**, `metadata.platformOwned = "true"`, `metadata.platformFeeInCents = "0"`, and Stripe Tax calculates cleanly (`managed_payments: { enabled: false }` accepted).
  - Shop success redirect unlocks `/dashboard/library` immediately (bundles explode into member products) without waiting on webhooks; replaying `checkout.session.completed` does not duplicate orders, queue items, or emails.
  - Full refund succeeds via QStash (`/api/webhooks/stripe-process`) without `reverse_transfer` / `refund_application_fee` errors and updates order/commission status.
- [ ] **Third-party connected studio (`usePlatformStripeAccount: false`) payment pass:**
  - Mint an invite → onboard an external studio via Accounts v2 → verify `account.updated` passes `STRIPE_CONNECT_WEBHOOK_SECRET` verification and transitions `profileStatus` from `draft` → `published`.
  - Complete 1 checkout and confirm `transfer_data.destination`, `application_fee_amount` (both standard 5% launch fee and `waivePlatformFees: true` processing-floor rate), and full refund unwinding (`reverse_transfer` + `refund_application_fee`).

---

## 3. Production Env, Secrets & Lockout Probes

Cross-check against `.env.example`:

- [ ] **No dev/test leaks:** live Stripe keys, `EMAIL_MOCK_MODE=false`, `ALLOW_E2E_SEED` unset, no `localhost` URLs in `NEXT_PUBLIC_SERVER_URL` / `NEXTAUTH_URL` / `INTEGRATIONS_REDIRECT_ORIGIN`.
- [ ] **Domain & CSP alignment:** `NEXT_PUBLIC_ROOT_DOMAIN`, `COOKIE_DOMAIN`, and `NEXT_PUBLIC_COOKIE_DOMAIN` match the production domain. If the live root domain is anything other than `2monke.com` / `2monke.xyz`, update `src/lib/security/csp.js` (`PLATFORM_FRAME_ANCESTORS` / `frame-src`) and `next.config.mjs`.
- [ ] **Private storage & push keys:** `S3_PRIVATE_BUCKET` set; `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` / `VAPID_SUBJECT` generated once and locked.
- [ ] **Rate limiting & bot protection (required for `/waitlist` and public forms):** `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN` and `NEXT_PUBLIC_TURNSTILE_SITE_KEY` + `TURNSTILE_SECRET_KEY` are set to real production values (not placeholders) — both fail open if absent or left as `.env.example` placeholders.
- [ ] **Prod lockout endpoints:**
  - `POST /api/seed` returns `403`.
  - `GET /api/diag/pool` returns `401` anonymously and healthy pool stats (`max: 5`) for admin.
  - `/api/graphql-playground` is disabled.

---

## 4. Auth, OAuth & Artist Invites

- [ ] **Google & Discord sign-in (cold start):** verify `NEXTAUTH_SECRET`, `NEXTAUTH_URL`, provider `issuer`, `15000ms` timeout, and separate `DISCORD_AUTH_CLIENT_ID` / `DISCORD_AUTH_CLIENT_SECRET`.
- [ ] **Discord bot / social integration linking:** test independently from sign-in; confirm `INTEGRATIONS_REDIRECT_ORIGIN` matches Discord Developer Portal redirect URI byte-for-byte (`/api/integrations/discord/callback`).
- [ ] **Email/password + Turnstile:** signup → `/verify` → login → forgot/reset password (confirm `?token=` survives platform host rewrites) → logout; zero Turnstile CSP errors.
- [ ] **Cross-host sessions:** login on platform root persists on `<studio>.<root>` (`COOKIE_DOMAIN`); login on a custom domain works with host-only cookies + `/studios` session transfer.
- [ ] **Invite-only artist onboarding:** with `ARTIST_REGISTRATION_OPEN` unset, `/onboarding` redirects anonymous visitors to `/platform-home`; admin-minted `/invite/<token>` creates a studio once and rejects reuse.

---

## 5. Core User Journeys & Multi-Tenant Isolation

- [ ] **Full commission lifecycle:** open sprint → `/apply` + presigned S3 PUT → QStash AI quote (`/api/webhooks/ai-process`) → artist approves/prices → customer pays → item enters `Queue` with weighted checklist → artist/customer chat → private deliverable (`RawMedia`) upload & `/api/deliverables/[id]` download → `CommissionReview` moderation → renders in `commissionReviews` block.
- [ ] **Closed/full commission round:** `/apply` cleanly blocks new submissions and displays upcoming-round teaser when configured.
- [ ] **Host route boundaries:**
  - Platform root serves `/`, `/waitlist`, `/studios`, `/how-to`, `/tos`, `/privacy-policy` (and `/discover` when `DISCOVER_ENABLED=true`, otherwise `/discover` redirects to `/`), and returns `404` on studio-only routes (`/shop`, `/queue`, `/tip`, `/prices`, `/apply`).
  - Studio host serves studio legal pages (never platform fallback) and redirects `/onboarding` → `/`.
  - Random nonexistent subdomain (`nope-123.<root>`) returns `404` via negative cache (no Postgres hit on repeat).
- [ ] **Tenant & audience isolation:**
  - `draft` studio is hidden from anonymous visitors and other artists, visible only to owner/admin and live preview.
  - Logged-in customer can read public studio pages/media/reviews, but is denied another customer's commission, chat room, `/api/deliverables/[id]`, and unpurchased `/api/files/[id]`.
  - Artist A cannot read/mutate Studio B data, list `customers` via REST, or escalate `roles` / `tenants` on `users`.

---

## 6. Custom Domain Cutover, Async Infra, Mobile & SEO

- [ ] **Custom domain cutover (e.g. `vronyakat.com`):** move domain from legacy Ronya Vercel project to 2monke Vercel project (or attach via Studio Settings when `VERCEL_API_TOKEN` is set) → verify TLS, login, checkout, presigned PUT upload, `@font-face` custom font loading (requires CloudFront `Access-Control-Allow-Origin` response headers), and `/admin` live preview iframe with zero CSP console errors.
- [ ] **Admin CMS & cache invalidation:** edit a page/pricing block and theme in `/admin`, save, and confirm storefront + `/discover` caches update immediately.
- [ ] **Upstash QStash workers:** check QStash dashboard for 200s (no signature failures or timeouts) on `/api/webhooks/{stripe-process,ai-process,email,push,discord}`.
- [ ] **Brevo email deliverability:** verify real inbox delivery (and spam check) for verification, invite, payment, and commission-update emails; confirm `/api/email-logo/[id]` renders and CTA links point to production host.
- [ ] **Web Push & Discord `/ask` (if enabled):** subscribe and receive a push notification; test Discord `/ask` against `/api/discord/interactions` to confirm `HELP_SERVICE_TOKEN_SECRET` matches the Cloudflare Help Service worker.
- [ ] **Real iOS Safari & Android Chrome:** inputs do not auto-zoom on focus, carousels/drawers swipe cleanly, zero horizontal overflow, mobile admin header menu + save dock work, zero CSP console errors.
- [ ] **SEO endpoints:** `/sitemap.xml` and `/robots.txt` return production hosts and expected public routes only.
