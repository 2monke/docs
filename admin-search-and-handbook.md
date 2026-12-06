---
status: shipped
collections: []
features: [admin-search, admin-docs]
---

# Admin search and the handbook

> **Status**: shipped 2026-12-06 on `feat/handbook` (`e1386f82`).
> **Related**: `docs/admin-ux-information-architecture-and-dashboard.md` (the
> dashboard search sits above), `docs/guided-studio-setup-tour.md` (the tours
> indexed as guides), `docs/customer-help-assistant.md` (the corpus this copies),
> `docs/admin-navigation-and-leave-guard.md` (the guard palette navigation
> respects).

## The problem

An artist opens `/admin` with a goal, not a noun. "I need to add a product."
The admin has 30 collections, 2 globals and 12 custom screens, but the landing
page offers four area doors and a handful of shortcuts. The names that are
obvious to whoever built the collection are not the words the artist types:
`Sprints` is called *Commission Rounds* on screen, the review collections are
hidden behind one moderation screen, and half the plumbing collections never
appear in navigation at all.

Two decisions define what this feature is:

1. **It searches the admin, not the database.** Typing "Aria" does not return a
   customer record. List views already search their own records, and record
   search answers a different question ("find this row") than the one an artist
   has when they are lost ("where do I do this").
2. **Every result is a destination.** A search result is a screen, an action, a
   guide step or an article section. Nothing here is a document to read in place
   unless it is the handbook, which exists precisely to be read.

| It finds | It deliberately does not find |
| --- | --- |
| Screens the session may open | Individual commission, order or customer records |
| Permission-checked actions ("Create a product") | Field values inside a record |
| Setup-tour steps, with their tips as keywords | Rich-text bodies (page copy, chat messages) |
| Handbook articles and their `##` sections | Anything the session cannot read |

## Two surfaces, one catalog

```
                    ┌──────────────────────────────────────────┐
  header trigger ──▶│                                          │
  phone FAB      ──▶│  AdminSearchPalette  (one instance,      │
  dashboard field──▶│  mounted in the branded admin header)    │
                    └───────────────┬──────────────────────────┘
                                    │ first open
                                    ▼
                    ┌──────────────────────────────────────────┐
                    │ getAdminSearchSession()  (server action) │
                    │  payload.auth        session + perms     │
                    │  getNavGroups        read-visible,       │
                    │                      translated labels   │
                    │  getVisibleEntities  admin.hidden        │
                    │  createLocalReq      tenant context      │
                    └───────────────┬──────────────────────────┘
                                    │ filtered entries
                                    ▼
                    ┌──────────────────────────────────────────┐
                    │  buildSearchCatalog()                    │
                    │   tasks (curated, permission-gated)      │
                    │   screens (Payload nav + custom views)   │
                    │   handbook articles + sections           │
                    │   guides (tour steps)                    │
                    └───────────────┬──────────────────────────┘
                                    │ AdminSearchEntry[]
                                    ▼
                    ┌──────────────────────────────────────────┐
                    │  rankEntries()  — pure, in the browser   │
                    └──────────────────────────────────────────┘

  /admin/handbook ──▶ HandbookViewServer ──▶ HandbookView
                       (DefaultTemplate)      (articles + own search,
                                               same scorer)
```

The catalog is built **once per page load**, on first palette open, and then
ranked entirely client-side. That split is the whole design: authorization needs
a request, ranking does not.

## The catalog: four kinds of answer

| Kind | Group | Built from | Count |
| --- | --- | --- | --- |
| `task` | Do | `src/features/admin-search/lib/tasks.ts` | 26 curated |
| `screen` | Go to | Payload's `getNavGroups` + `ADMIN_CUSTOM_VIEWS` | all visible entities + 7 custom views |
| `article` / `section` | Docs | `content.generated.ts`, split on `##` | 18 articles, one entry per section |
| `guide` | Guides | `SETUP_TOUR_STEPS` + `TOURS` | 25 steps + tour entry points |

**Tasks are curated, on purpose.** Deriving them from permissions alone would
offer an admin "Create Push Subscription" and "Create Studio Domain": legal, and
useless. Each task names a real screen, carries the synonyms an artist is likely
to type, and is still gated on the permission it would exercise, so a task can
never appear for someone who would be refused.

**Screens come from Payload, not a list we maintain.** `getNavGroups` keeps only
entities with read access and resolves translated labels, which means a new
collection, a changed label, or a tightened `access` block reaches search
without touching this feature. Two additions sit on top: seven custom views
(Payouts, Integrations, Studio, Artist Profile, Shop Settings, Reviews,
Handbook), and *direct links* so `Theme` opens the studio's own Theme document
rather than a list that immediately redirects.

**Guide tips are keywords, not body copy.** The tour curriculum already contains
the best "how do I" writing in the product; indexing `tips` is why "bank
account" finds the payouts step.

## Authorization happens once

The client never decides what is searchable. Five gates run server-side in
`getAdminSearchSession`:

1. `payload.auth({ headers })` resolves the session and its per-entity
   permissions. No session, no catalog.
2. `permissions.canAccessAdmin` must be true. A customer session gets nothing.
3. `getNavGroups` drops every entity without read permission and resolves
   labels. This is why an artist cannot find Customers or the legal globals.
4. `getVisibleEntities` applies each collection's `admin.hidden` rule.
5. `buildTaskEntries` checks the `create` permission a create action would use.

This ordering matters because `admin.hidden` is **stripped from the client
config** (`serverOnlyCollectionAdminProperties` in
`@payloadcms/payload/dist/collections/config/client.js`). A browser-built index
would have to re-implement every `hidden: ({ user }) => …` rule, which is a
second role map waiting to drift. The client receives a filtered array and can
only rank it.

A failure is never fatal: if the action throws or returns `null`, the palette
shows "Search is unavailable" and the dashboard remains navigable. Search is
orientation, not the task itself.

## How ranking works

`src/features/admin-search/lib/score.ts` is a pure function over the entry list,
so every rule below is testable without a browser or a database.

1. **Normalize** (`lib/normalize.ts`): lowercase, strip diacritics, collapse
   punctuation. `Café`, `cafe` and `cafe,` agree.
2. **Tokenize**: drop stop words (`how`, `do`, `my`, `where`…) and tokens under
   two characters, cap at six tokens. A query made only of stop words keeps its
   raw tokens and simply matches nothing, rather than matching everything.
3. **Score** each token against the entry, best field wins:

   | Field | exact | prefix | substring | subsequence |
   | --- | --- | --- | --- | --- |
   | title | 100 | 80 | 55 | 20 |
   | keywords | 90 | 70 | 45 | 15 |
   | subtitle | 35 | 26 | 18 | 6 |
   | body (sections) | 18 | 12 | 8 | 0 |

   Every entry also gets a kind boost: task +30, screen +20, guide +10,
   article +6, section +2. An exact whole-title match adds 60.
4. **AND first, OR only if thin.** If at least three entries match *every*
   token, only those are shown. Otherwise partial matches are admitted with a
   penalty scaled by how many tokens they satisfied. This is what lets "add a
   product" find *Create a product* when one word is a synonym miss.
5. **Cap.** 18 results ranked, then three per group, in the fixed order
   Do → Go to → Docs → Guides, so one long handbook article cannot flood the
   list.

The empty state is not an alphabetical dump: six tasks then four screens, which
doubles as a "what can I even do here" menu.

**Golden queries** are pinned in `tests/int/admin-search.int.spec.ts`, so a
label change that breaks the vocabulary fails in CI:

`create product` → Create a product · `add a product` → Create a product ·
`get paid` → Payouts · `open a round` → Commission Settings rounds view ·
`hide shop` → Show or hide your shop · `discord` → notifications/integration ·
`payout schedule` → that handbook section · `branding` → the theme article and
the theme task · `THÉME` → Theme.

## The handbook

`/admin/handbook`, registered as a Payload custom view
(`views.handbook` in `payload.config.ts`, entry in the admin import map).
`HandbookViewServer` supplies the admin chrome; `HandbookView` does the reading.

- **Reading order, not alphabetical.** `ADMIN_DOC_READING_ORDER` puts *Getting
  Started* first, then pages, theme, commissions, products, reviews,
  notifications, announcements, media, payouts. Anything unlisted sorts after,
  by title.
- **Audiences in a fixed order**: your studio, account and support, then what
  customers are told. Buyer articles are included deliberately: an artist should
  be able to read exactly what their customer sees, and each result says so.
- **Phones get a picker, not eighteen links.** Below 1024px the article list
  collapses into a single toggle showing the current article, so the H1 is
  visible on arrival. On desktop the list is always open.
- **Deep links work.** A search hit opens
  `?article=<slug>#<section>`, and `scroll-margin-top` keeps the heading clear
  of the sticky header. The "On this page" rail appears at ≥1180px with scroll
  spy.
- **Search is the same scorer** as the palette, run over the same article and
  section entries, so "payout schedule" lands on the heading rather than the top
  of the article.

## The corpus and its pipeline

Markdown is the source of truth. It lives with the feature because the admin
must render it without a network call:

```
src/features/admin-docs/content/{artists,shared,buyers}/*.md
        │  yarn docs:sync   (scripts/sync-admin-docs.ts)
        ▼
src/features/admin-docs/content.generated.ts   ← imported by the view and the catalog
        │
        └── tests/int/admin-docs.int.spec.ts fails if the module drifts from disk
```

- **Provenance**: copied from `2monke/help-service` `corpus/` at `c9702ea`. The
  help service remains the runtime source for the Discord bot and
  `/api/help/ask`; this copy exists so the handbook and palette can render
  offline. `content/SOURCE.md` states the sync policy and every deliberate
  divergence.
- **11 artist, 2 shared, 5 buyer articles.** Six artist articles were written
  here because the corpus had no coverage: pages and navigation, themes and
  branding, commission settings, notifications and Discord, announcements, and
  where uploads live.
- **Corrected on import.** The corpus described an admin that no longer exists:
  a standalone *Sprints* collection (hidden; rounds live under Commission
  Settings), separate review collections (both hidden behind `/admin/reviews`),
  a "Payments tab" (it is Payouts), "Add New"/"Publish" for products (Create
  Product, *Is Hidden* off), and "Studio Settings" (the screen is *Studio*). The
  product name was normalized from "ArtPack" to **2monke**.
- **Only `status: published` is served.** Drafts and unknown audiences are
  filtered when the module is generated, not at render time.

### Diagrams

The corpus has one markdown extension, because plain markdown cannot express a
flow or a mapping that survives a 390px screen:

````markdown
```diagram steps
Customer pays | Stripe charges the card at checkout
Your Stripe balance | Credited straight away, minus the platform fee
```

```diagram pairs
Brand logo | Theme
Avatar | Artist Profile
```

```diagram note warning
Deleting a product cannot be undone.
```
````

`lib/markdown.ts` parses these into data blocks (`figure` / `note`), and
`MarkdownBody` renders them as elements. Steps are a vertical numbered flow
with a connector rail; pairs are a definition list that stacks on a phone and
becomes two columns at 640px; notes are callouts whose tone is carried by an
icon and a label as well as colour.

Three properties make this worth the extension rather than screenshots:

- **They do not rot.** A diagram encodes a concept, not the current UI chrome,
  so a restyle does not invalidate it. A screenshot would.
- **They are searchable.** `blocksToPlainText` indexes diagram labels, so
  "Brand logo" and "payout schedule" are findable vocabulary.
- **They are lintable.** `yarn handbook:check` validates the kind, the tone, the
  row separator, the caption and the row count. An unknown kind falls back to a
  visible code block in the parser and is an error in the linter, so a typo
  cannot ship as silent ASCII.

A caption on `pairs` is optional: most blocks sit under a heading that already
names them, and a `figcaption` repeating that heading is noise.

## Navigating without losing work

The palette originally called `router.push`, which stepped around the admin's
unsaved-changes guard: the guard only intercepts anchor clicks, so choosing a
result mid-form would have discarded edits silently.

`src/features/admin-search/lib/navigate.ts` dispatches a real, cancelable click
on a detached anchor instead:

- the guard's window-capture listener sees it first and, if the form is dirty,
  cancels it and opens its confirmation modal;
- a listener on the anchor always cancels the browser's own navigation, so the
  detached anchor never triggers a page load;
- only when the guard did not cancel does the client-side navigation run.

Verified live: choosing a result on a dirty product form opened *"Leave without
saving"* and the URL stayed put. Pinned by
`tests/int/admin-search-navigation.int.spec.ts`.

## UI surfaces

| Viewport | Entry points | Palette |
| --- | --- | --- |
| ≥ 769px | Header pill (`⌘K` / `Ctrl K` anywhere), dashboard field | Centered dialog, 640px, max 68vh |
| ≤ 768px | Bottom-right **Search** FAB, dashboard field | Full-screen sheet, safe-area padded |

On `/admin/handbook` the FAB is hidden (it would cover the article) and replaced
by a docked "Search screens and actions" button that hides while searching.

Styling lives in `src/app/(payload)/styles/_admin-search.scss` and consumes the
admin token contract only (`--ap-accent-*`, `--ap-radius-*`, `--ap-shadow-*`,
`--theme-elevation-*`). The file is watched by
`tests/int/admin-theme-contract.int.spec.ts`, so a colour or radius literal
fails the build.

Two guards are worth knowing about:

- **Stale headers.** Payload keeps the previous view's header mounted with an
  inline `display: none`. Portals escape that hide, so every mounted palette
  would answer `⌘K` and two dialogs would open. The palette only responds when
  its own header is visible.
- **Global input styles.** The admin styles every text input with `!important`
  (height, border, radius, focus ring). The palette's command line resets those
  within the dialog so the bar, not the input, owns the focus indicator.

## Files

| File | Role |
| --- | --- |
| `src/features/admin-search/actions/get-admin-search-session.action.ts` | The only authorization surface. Builds the catalog for one session. |
| `src/features/admin-search/lib/catalog.ts` | Assembles tasks, screens, docs and guides into one entry list. |
| `src/features/admin-search/lib/tasks.ts` | 26 curated actions with keywords, permissions and direct-link slugs. |
| `src/features/admin-search/lib/screens.ts` | Custom views + the Payload-nav adapter. |
| `src/features/admin-search/lib/guides.ts` | Tour steps and tour entry points. |
| `src/features/admin-search/lib/docs.ts` | Article and section entries. |
| `src/features/admin-search/lib/score.ts` | Weights, AND/OR passes, grouping. |
| `src/features/admin-search/lib/normalize.ts` | Folding, stop words, tokenizer. |
| `src/features/admin-search/lib/navigate.ts` | Guard-aware navigation for palette results. |
| `src/features/admin-search/components/AdminSearchPalette.tsx` | The dialog: loading, empty, results, keyboard. |
| `src/features/admin-search/components/HighlightedText.tsx` | Match highlighting shared by palette and handbook. |
| `src/features/admin-search/components/AdminSearchTrigger.tsx` | Desktop header pill and phone FAB. |
| `src/features/admin-search/components/DashboardSearchField.tsx` | The landing-page entry point. |
| `src/features/admin-docs/components/HandbookView.tsx` | Reading order, picker, TOC, pager, own search. |
| `src/features/admin-docs/lib/markdown.ts` | Dependency-free markdown to data blocks (no HTML). |
| `src/features/admin-docs/lib/articles.ts` | Frontmatter parsing and publication filtering. |
| `src/features/admin-docs/content.generated.ts` | Generated article module. Do not edit. |
| `src/components/admin/HandbookViewServer.tsx` | Payload view wrapper for `/admin/handbook`. |
| `src/app/(payload)/styles/_admin-search.scss` | Both surfaces, token-only. |
| `scripts/sync-admin-docs.ts` | `yarn docs:sync`. |
| `scripts/check-handbook.mjs` | `yarn handbook:check`: the article linter, also a CI step. Its rules are pinned by `tests/int/admin-handbook-lint.int.spec.ts`. |
| `.agents/skills/admin-handbook/SKILL.md` | The article standard writers follow. |

Touched: `src/components/admin/CustomAdminHeader.tsx` (palette, trigger, FAB),
`src/components/admin/DashboardViewServer.tsx` (dashboard field),
`src/payload.config.ts` (handbook view), `src/app/(payload)/admin/importMap.js`,
`src/app/(payload)/custom.scss`, `src/features/admin-dashboard/lib/areas.ts`
(Handbook card), `src/lib/utils/admin-ia.ts` (area mapping), `src/lib/tour/state.ts`
and `src/components/admin/tour/useTourRunnerState.ts` (guide step targeting),
`src/features/admin-navigation/components/NavItemIcon.tsx` (handbook and guide
glyphs).

## Verification

```bash
yarn tsc --noEmit

yarn test:unit \
  tests/int/admin-docs.int.spec.ts \
  tests/int/admin-search.int.spec.ts \
  tests/int/admin-search-highlight.int.spec.ts \
  tests/int/admin-search-navigation.int.spec.ts \
  tests/int/admin-dashboard-areas.int.spec.ts \
  tests/int/admin-theme-contract.int.spec.ts

node scripts/quality-gates.mjs
```

What these prove: the generated module matches the markdown (drift gate), the
corpus parses and ships no drafts, hard-wrapped list items survive, the golden
queries resolve, permission filtering hides what it should, custom views on the
dashboard are all searchable, palette navigation respects the leave guard,
highlighting merges phrases, the stylesheet stays inside the token contract, and
the handbook view and its import-map entry are wired.

Also verified in a real browser (Playwright against the dev server, 1440×900 and
390×844): `⌘K` opens and focuses the input; "theme" + Enter opens the studio's
Theme document; handbook search finds *Payout Schedule and Fees* and deep-links
to it; the phone sheet measures exactly 390×844 and closes from **Cancel**; the
picker switches articles; no console errors.

Not verified: the dark admin theme (the admin is pinned light), and behaviour
against a production build.

## How to extend

**Add a task.** Append to `ADMIN_TASKS` with `entity`/`global`, the permission it
needs, and the synonyms an artist would type. `tests/int/admin-search.int.spec.ts`
covers the id list and the create-permission filter, so a task pointing at a
hidden collection fails.

**Add or edit an article.** Follow `.agents/skills/admin-handbook/SKILL.md`.
Edit the markdown under `src/features/admin-docs/content/<audience>/`, then run
`yarn handbook:check` and `yarn docs:sync`. Reading order comes from each
article's `order` frontmatter, so adding an article never means editing a list in
code. `yarn handbook:check` runs in CI (the `Handbook structure` step) and
enforces frontmatter, section shape, the `## If something goes wrong` section on
every artist article, forbidden marketing words, em dashes, over-long bold
labels, one-item lists, and the diagram block rules. Its own rules are pinned by
`tests/int/admin-handbook-lint.int.spec.ts` against throwaway corpora, so a rule
that stops catching something fails there. The drift test fails if the generated
module is stale.

**Add a custom view.** Register it in `payload.config.ts`, add the import-map
entry (the spec asserts both for the handbook), add it to `ADMIN_CUSTOM_VIEWS`
so it is searchable, and add a dashboard card if it belongs on one. The spec
fails with the href of any dashboard card that search cannot find.

## Known limits

- **Metadata, not full text.** Rich-text bodies (page copy, chat messages,
  product descriptions) are not indexed. Making them searchable needs a text
  extraction step or a real index; it is not a configuration change.
- **Latin script only.** `normalizeText` keeps `[a-z0-9]`, so a CJK query
  normalizes away and returns nothing. Supporting it needs a tokenizer that does
  not split on non-ASCII.
- **Short queries.** Tokens under two characters are ignored, so single-letter
  searches do nothing.
- **The corpus is a copy.** It can lag `2monke/help-service`; `SOURCE.md` is the
  contract for how it is synced and where it deliberately diverges.
- **No localization.** Articles are English only.
- **Light theme only**, matching `admin.theme: 'light'`. If the dark ramp is
  revived, `_admin-search.scss` needs a pass, and the theme-contract spec will
  not catch contrast there.

## Debug reference

| Symptom | Likely cause | Check |
| --- | --- | --- |
| Palette says "Search is unavailable" | Action threw or returned `null`; look for `[ADMIN-SEARCH]` in the server log | `getAdminSearchSession` try/catch, `payload.auth` |
| A screen an artist can see is missing | `admin.hidden`, no read permission, or a custom view not in `ADMIN_CUSTOM_VIEWS` | `getNavGroups` output vs `visibleEntities` |
| A task appears for the wrong role | `entity`/`permission` fields wrong in `ADMIN_TASKS` | `buildTaskEntries`, the create-permission spec |
| Search returns nothing for a real word | Query is stop words or under two characters | `tokenize` in `lib/normalize.ts` |
| Two dialogs open on `⌘K` | Slot-visibility guard removed | `isOwnerVisible` in `AdminSearchPalette` |
| Result opens the wrong screen | Stale `directLinks` or a missing `directSlug` | `getDirectNavLinks`, `resolveTaskHref` |
| Edits lost after choosing a result | Navigation bypassed the leave guard | `navigate.ts`, `tests/int/admin-search-navigation.int.spec.ts` |
| Handbook text is stale | Markdown edited without regenerating | `yarn docs:sync`, `tests/int/admin-docs.int.spec.ts` |
| A list renders as stray paragraphs | Markdown continuation-line handling | `parseMarkdown` in `lib/markdown.ts` |
| A diagram renders as literal ASCII | Unknown kind or malformed fence, which the parser intentionally degrades to a code block | `yarn handbook:check`; `parseFigureFence` |
| `yarn handbook:check` fails in CI with "Cannot find module" | The script is matched by the `/scripts/*` ignore rule and has no `!` negation | `.gitignore`; `tests/int/package-scripts.int.spec.ts` |
