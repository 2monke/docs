# Access Control Matrix

Derived from the collection and access-control source on
`fix/multi-tenant-isolation-hardening` at `87e948bf`.
Last re-derived: 2026-12-11 (`artist-waitlist` collection derived across all four audiences; see `tests/int/artist-waitlist.int.spec.ts`; `users` field guards verified in `tests/int/admin-field-locks.int.spec.ts`). This is the reference for
"who can read or change what" across the four audiences that hit the app:

- **Anonymous** — no session.
- **Customer** — `customers` collection (buyers).
- **Artist** — `users` collection without the `admin` role.
- **Admin** — `users` collection with `roles: ['admin']`.

## Legend

| Symbol | Meaning |
| --- | --- |
| `—` | Denied |
| `all` | Every studio |
| `all*` | Every studio, or just the selected one while a tenant-switcher cookie is set (see note 1) |
| `host` | Rows belonging to the studio that serves the request (resolved from `Host`) |
| `tenant` | Rows belonging to the artist's assigned studios (`user.tenants`) |
| `own` | Rows the caller owns (self, own uploads, own room, own review) |
| `pub` | The published/visible subset (`isHidden: false`, `status: published`, `isPrivate: false`) |
| `purchased` | Rows tied to something the caller bought |
| `authed` | Any valid session |

> **Note 1 — admin + tenant switcher.** Read rules built on
> `ownTenantOnlyQuery` return `true` for an admin with no
> `payload-tenant-context` cookie, and `{ tenant: <selected> }` when the admin
> has picked a studio. Mutation rules built on `ownTenantOnly` return `true`
> for admins unconditionally. Rules that check `roles.includes('admin')`
> explicitly return `true` for admins regardless of the switcher.

> **Note 2 — where access is evaluated.** The Payload REST API is mounted at
> `/api` (`src/app/(payload)/api/[...slug]/route.ts`) and `src/proxy.ts`
> excludes it, so these functions are the only gate for REST and GraphQL.
> Server Components and Server Actions read through the Local API with
> `overrideAccess`, which bypasses them by design — those paths are constrained
> by the query arguments they pass, not by this table.

## Read access

| Collection | Anonymous | Customer | Artist | Admin |
| --- | --- | --- | --- | --- |
| `announcements` | host | host | tenant | all* |
| `artist-waitlist` | — | — | — | all |
| `artists` | all | all | own + studio roster | all |
| `chat-messages` | — | own rooms | tenant | all* |
| `chat-rooms` | — | own rooms | tenant | all* |
| `commission-reviews` | host + pub | host + pub, own | tenant | all* |
| `commission-seats` | host | host | tenant | all* |
| `commission-settings` | host | host | tenant | all |
| `commissions` | — | own | tenant | all* |
| `connected-accounts` | — | own | own | all |
| `customer-references` | — | own | tenant | all* |
| `customers` | — | own record | — | all |
| `digital-assets` | — | purchased (by id only) | tenant | all* |
| `invites` | — | — | — | all |
| `media` (metadata) | host | host | tenant | all* |
| `media` (file fetch) | all | all | tenant | all* |
| `notification-settings` | — | — | tenant | all |
| `orders` | — | own | tenant | all* |
| `pages` | host + visible | host + visible | tenant | all* |
| `product-media` (metadata) | host | host | tenant | all* |
| `product-media` (file fetch) | all | all | tenant | all* |
| `product-reviews` | host + pub | host + pub, own | tenant | all* |
| `product-types` | host | host | tenant | all* |
| `products` | host + visible | host + visible | tenant | all* |
| `push-subscriptions` | — | own | own | all |
| `queue` | — | — | tenant | all* |
| `raw-media` | host + public | own, host + public | tenant | all |
| `sprints` | host | host | tenant | all* |
| `studio-domains` | — | — | tenant | all |
| `studios` | — | — | owner or assigned | all |
| `themes` | — | — | tenant | all |
| `tips` | — | — | tenant | all |
| `users` | — | — | own record | all |

### Read notes

> **Customers are treated like visitors on public collections.** Every public
> read rule uses `isPublicVisitor(req.user)` — true for anonymous callers and
> for `customers` — and then host-scopes. This was not always so: five rules
> special-cased only *no user at all* and fell through to
> `ownTenantOnlyQuery`, which denies any non-artist, so a signed-in customer saw
> less than the same person logged out. Fixed in `fe5d36c0`; pinned by
> `tests/int/anonymous-access.int.spec.ts`.

- **`artists` is the only fully public collection.** It is a roster of public
  profiles (`name`, `avatar`, `bio`, `studios`); it has no email or credential
  field.
- **`tips` excludes customers entirely**, including their own tip record. Tips
  are modelled as the artist's revenue record.
- **`digital-assets`** denies customers on list requests (`id` is required) and
  otherwise defers to a purchase check; an artist's files live behind the
  `files` route with its own tenant check.
- **`customers`** denies artists outright — an artist cannot read a customer
  record directly, even one who commissioned them. Operational reads go
  through scoped actions.
- **`media` / `product-media` files** (`/api/media/file/<name>`) are served to
  anyone because they are public assets addressed by UUID; only the metadata
  (list and by-id JSON) is host-scoped. See `src/access/publicMediaRead.ts`.
- **`studios`** is not public: the storefront resolves a studio by host through
  the Local API, not through REST.

## Create access

| Collection | Anonymous | Customer | Artist | Admin |
| --- | --- | --- | --- | --- |
| `announcements` | — | — | tenant | all |
| `artist-waitlist` | — | — | — | all |
| `artists` | — | — | own (one profile per user) | all |
| `chat-messages` | — | — | — | all |
| `chat-rooms` | — | — | tenant | all |
| `commission-reviews` | — | own | — | — |
| `commission-seats` | — | — | tenant | all |
| `commission-settings` | — | — | tenant | all |
| `commissions` | — | own | — | all |
| `connected-accounts` | — | own | own | all |
| `customer-references` | — | authed | authed | all |
| `customers` | authed (registration) | — | — | all |
| `digital-assets` | — | — | tenant | all |
| `invites` | — | — | — | all |
| `media` | — | authed | authed | all |
| `notification-settings` | — | — | tenant | all |
| `orders` | — | — | — | all |
| `pages` | — | — | tenant | all |
| `product-media` | — | — | tenant | all |
| `product-reviews` | — | own | — | — |
| `product-types` | — | — | tenant | all |
| `products` | — | — | tenant | all |
| `push-subscriptions` | — | own | own | all |
| `queue` | — | — | tenant | all |
| `raw-media` | — | — | tenant | all |
| `sprints` | — | — | tenant | all |
| `studio-domains` | — | — | — | all |
| `studios` | — | — | — | all |
| `themes` | — | — | — | all |
| `tips` | — | — | — | all |
| `users` | — | — | — | all |

### Create notes

> For artist creates, "tenant" is enforced by `associateTenant` in
> `beforeValidate`: the tenant is taken from the session and any client-supplied
> value is overwritten, so the REST access function does not have to reject a
> foreign tenant itself.

- **Chat messages cannot be created over REST at all.** Every message goes
  through `postRoomMessageAction`, which enforces rate limiting, sanitization,
  room membership and cross-room/cross-tenant validation before writing with
  `overrideAccess`. Direct creates stay admin-only so the action is the only
  door.
- **Reviews are customer-only.** `customerOnly` excludes admins as well; an
  admin cannot author a review on a customer's behalf through REST.
- **`customers` creation is open** — that is registration. Registration is a
  Server Action and Payload's own create path; the field guards below still
  apply.
- **`artist-waitlist` is admin-only over REST/GraphQL.** Public signups from `/waitlist` go exclusively through `joinWaitlistAction`, which validates fields, enforces `waitlistRateLimiter` + Cloudflare Turnstile, deduplicates emails, writes with `overrideAccess`, and sends a confirmation email.
- **`commissions` are customer-created.** Artists do not create commissions;
  they manage them after submission.

## Update and delete access

| Collection | Update | Delete |
| --- | --- | --- |
| `announcements` | tenant / admin | tenant / admin |
| `artist-waitlist` | admin | admin |
| `artists` | own / admin | admin |
| `chat-messages` | nobody | tenant / admin |
| `chat-rooms` | tenant / admin | tenant / admin |
| `commission-reviews` | tenant / admin | tenant / admin |
| `commission-seats` | tenant / admin | tenant / admin |
| `commission-settings` | tenant / admin | admin |
| `commissions` | tenant / admin | tenant / admin |
| `connected-accounts` | own / admin | own / admin |
| `customer-references` | tenant / admin | tenant / admin |
| `customers` | own / admin | admin |
| `digital-assets` | tenant / admin | tenant / admin |
| `invites` | admin | admin |
| `media` | tenant / admin | tenant / admin |
| `notification-settings` | tenant / admin | admin |
| `orders` | admin | admin |
| `pages` | tenant / admin | non-system page, own tenant / admin |
| `product-media` | tenant / admin | tenant / admin |
| `product-reviews` | tenant / admin | tenant / admin |
| `product-types` | tenant (system types: toggle only) / admin | unused, non-system, own tenant / admin |
| `products` | tenant / admin | tenant / admin |
| `push-subscriptions` | own / admin | own / admin |
| `queue` | tenant / admin | tenant / admin |
| `raw-media` | tenant / admin | tenant / admin |
| `sprints` | tenant / admin | tenant / admin |
| `studio-domains` | admin | admin |
| `studios` | owner or assigned / admin | admin |
| `themes` | tenant / admin | admin |
| `tips` | admin | admin |
| `users` | own / admin | admin |

### Update and delete notes

- **`orders` and `tips` are immutable to artists.** Both are money records:
  artists read their studio's rows and cannot change a receipt.
- **`product-types`** cannot delete a system type, and cannot delete a custom
  type that any product still references.
- **`pages`** cannot delete a system page; a custom page is deletable only by
  an artist assigned to its studio.
- **`users`** cannot change their own or another user's `roles`, `tenants`, or
  `consents`: all three fields are admin-only on create and update
  (`adminRoleFieldAccess`) and hidden from non-admins in the Admin UI
  (`isAdminFieldCondition`). Combined with `tenant` field immutability on 17
  collections, a non-admin cannot escalate privileges or repoint a document to
  another studio.

## Field-level guards

Collection-level access says *which rows*; these say *which columns*.

| Field(s) | Collection | Guard |
| --- | --- | --- |
| `roles`, `tenants`, `consents` | `users` | create/update: admin only (`adminRoleFieldAccess`); hidden in Admin UI for non-admins |
| `tenant` | 17 tenant collections | update: `immutableTenantUpdateAccess` (non-admins cannot move a document between studios) |
| `claimToken`, `heldUntil`, `commission` | `commission-seats` | read/create/update: artists only |
| `accessToken`, `refreshToken` | `connected-accounts` | read/create/update: admin only |
| `discordWebhookUrl`, `discordCommentsWebhookUrl` | `notification-settings` | read: tenant access only |
| `amount`, `stripeSessionId` | `tips` | amount admin-only; Stripe id never public |
| `status`, `amount`, Stripe ids | `orders` | field-level refusal, so an artist cannot rewrite a sale |
| `prefix` | upload collections | `clientUploadPrefixAccess`: only a signed client-upload context, inside the tenant's namespace |
| `digitalFile` | `digital-assets` | served only through the gated `files` route |

## HTTP routes

| Route | Anonymous | Notes |
| --- | --- | --- |
| `/api/*` (Payload REST) | per table | the matrix above |
| `/api/:collection/file/:filename` | public asset | collection `read` with `isReadingStaticFile`; public uploads allowed, others denied |
| `/api/files/[id]` | 401 | session required, then tenant ownership |
| `/api/references/[id]` | 401 | session required, then owner/tenant |
| `/api/deliverables/[id]` | 401 | session required, then tenant ownership |
| `/api/chat/cache/[roomId]` | 401 | single-use ticket bound to the room |
| `/api/email-logo/[id]` | public | studio logo for inboxes, rate-limited, immutable cache |
| `/api/push/config` | public | VAPID public key only |
| `/api/revalidate-settings` | 401 | session required |
| `/api/diag/pool` | 401 | admin |
| `/api/stripe/connect/status` | 401 | session required |
| `/admin/handbook` | 307 → `/admin/login` | custom admin view gated on `req.user` + `permissions.canAccessAdmin`; customers redirect to `/admin/unauthorized`, artists & admins allowed |

## Known observations

1. **`tips` has no customer read path.** A customer cannot read the tip they
   sent. If a receipt surface is ever added for buyers, this rule needs a
   customer branch.
2. **`customerOnly` on reviews excludes admins.** Deliberate if reviews must
   originate from the buyer, but it means admin-authored seed reviews have to go
   through the Local API.
3. **Unregistered globals exist.** `src/globals/` contains `SiteSettings.ts`,
   `SocialSettings.ts` and `NotificationSettings.ts`, but `payload.config.ts`
   registers only `TermsOfService` and `PrivacyPolicy`. The other three are
   dead code and their `read: () => true` rules never take effect.
4. **`artists` is anonymous-readable by design** but it is also the one
   collection outside the tenant guard: there is no `host` scoping on it.
5. **Customer and visitor access now agree on public collections.** A signed-in
   customer receives exactly what an anonymous visitor on the same host
   receives for `announcements`, `sprints`, `commission-seats`, `pages` and
   `product-types`. `products`, `commission-settings`, `media` and
   `product-media` already behaved this way.

## How this was verified

- **Anonymous column:** every collection's `read` access was executed with an
  anonymous request. All deny except `artists`; the host-scoped rules deny when
  the host cannot be resolved (fail closed). The allow path for a resolvable
  studio host is pinned by `tests/int/anonymous-access.int.spec.ts` (20 tests).
- **Storefront path:** `tests/int/storefront-product-types.int.spec.ts` proves
  product types reach the shop through the Local API, so the REST restrictions
  never hide them.
- **Customer / artist / admin read columns, and every create/update/delete
  cell:** evaluated by invoking each access function with a customer, artist and
  admin request (mock payload, resolvable studio host). Cases that need a
  document id (`digital-assets` purchase check, `product-types` delete,
  `pages` delete) were evaluated at entity level and read from source for the
  doc-level branch.
- **Helper semantics:** read from  (`ownTenantOnly`, `ownTenantOnlyQuery`,
  `ownTenantOrCustomer`, `ownTenantOnlyCreate`, `isAdminOrSelf`, `adminOrSelf`,
  `studioOwnerOrAdmin`, `pageDeleteAccess`, `productTypeAccess`,
  `publishedReviewReadAccess`, `publicMediaReadAccess`, `rawMediaReadAccess`).
- **Field guards:** read from each collection's field definitions.

Re-derive after schema changes by inspecting the `access` block of each file in
`src/collections/` and the helper implementations in `src/access/`.
