---
status: plan
collections: [commission-settings, media, pages, queue, studios]
features: [pricing, studios]
reviewed: true
decided: 2026-12-04
---

# Pricing Sections as Page Blocks — Decision & Implementation Plan

**Status:** DECIDED 2026-12-04, revised the same day for **fragment blocks**. This
revision supersedes the 2026-10-13 proposal: the page is built from blocks that each
show one commission type (optionally one category), `pricesOrder` is replaced by block
order, and the Appearance controls in Commission Settings are removed. The earlier
analysis of the charging pipeline still holds (Appendix A).

**The decision:** pricing *presentation* moves onto the Prices page as `commissionPricing`
blocks. One block = one fragment: a commission type, or a single category inside it.
Commission Settings keeps the prices themselves and the artwork.

**Deployment assumption:** migration first, then the app deploy, on the test
environment. No legacy fallback branch is built — an empty Prices page is an explicit
empty page, not "not migrated yet". This matters because with fragments, "no block"
and "artist removed the block" are the same state, so a fallback would resurrect
content the artist deleted.

---

## 1. Why — the page composes itself invisibly

`/prices` has no configurable surface of its own. It is assembled by the route from
Commission Settings through three implicit rules:

1. **Category style is a visibility switch.** `fetchPricing` keeps only sections whose
   `layout` is a non-empty string (`studios.cache.ts`). An artist clearing "Category
   style" hides the section — there is no control labelled *hide*.
2. **Position is a hidden sort key.** `pricesOrder` orders the combined list; the
   artist's mental model is page order, and there is nothing on the page to reorder.
3. **Every priced category is on the page, always.** There is no way to show one type
   above another, split them around an FAQ, or build a page from chosen fragments.

The two failure modes this produces: "I added a category — why isn't it on my page?"
and "why is this section at the bottom?".

**A second, separate defect lives in the same fields.** `layoutShowsItemImages` allows
per-tier `exampleImages` uploads only for the `cards` layout, and
`layoutShowsCategoryImages` allows a gallery only for `showcase`. But tier artwork is
consumed by the **request form** at any layout — `selection-preview.ts` shows the
chosen tier's own artwork first, then the category gallery. An artist on "Simple list"
therefore cannot upload artwork the form would display. Removing `layout` from the
settings UI dissolves this gate; uploads become unconditional, with copy explaining
where each set appears.

**The seam is already half-built.** `src/blocks/PriceList.ts` exists but declares a
single `title` field that the renderer never reads, `Pages.ts` does not offer the
block, and `prices/page.tsx` filters it out to avoid double rendering.
`BLOCK_DATA_NEEDS` already maps `commissionPricing → ['pricing', 'activeSprints']`, and
`BlocksRenderer` already has the case. The data plumbing exists; the editable surface
was never built.

---

## 2. What moves, what stays

| Concern | Today | After |
| --- | --- | --- |
| Which categories appear, in what order | `layout` non-empty + `pricesOrder` | Blocks on the Prices page, in page order |
| Layout | `sections[].layout` | Each block's `style` |
| Section heading / note | `sections[].heading/subtitle` | Block `heading`/`note` (when the block names one category) |
| Category key, label, `selectable` | Commission Settings | **Stay** |
| Tier items, prices, descriptions | `pricingTiers` | **Stay** |
| Tier sample artwork (`exampleImages`) | `pricingTiers[].exampleImages` | **Stay** |
| Category gallery (`sections[].images`) | Commission Settings | **Stay** |
| AI guidelines, `slotMode` | Commission Settings | **Stay** |
| Workflow checklist | Commission Settings | **Stay** (see §11) |

**Why the artwork stays.** Both image sets are inputs to the request form, not page
decoration: `selection-preview.ts` prioritises the chosen tier's `exampleImages`, then
falls back to the category gallery via `collectCategoryImages`; the open-round cards
use the same galleries as their per-type artwork (`open-round-cards.ts`). Moving the
upload controls to the page would put them one document away from the form that
depends on them, and would break the form's preview pane for any category not on the
prices page.

**Why the prices stay.** `pricingTiers` is the charging source of truth for the form,
the AI estimator, and quotes. A second copy on a page document would drift. This is
the Model A rejection from the earlier analysis, unchanged.

---

## 3. The block — one fragment per block

The block is `commissionPricing`: it presents one commission type, or one category
inside it, with the prices the artist set. (It shipped as `priceList` and was renamed
before release — "price list" described the whole page, not the fragment, and said
nothing about the commission information it actually shows.) The renderer case,
thumbnail and data-need row carried over with the name. The block is scoped, not a
container for every section:

```ts
commissionPricing (block)
├── commissionType  text   — custom field: the studio's commission types
│                            empty = every type (legacy / Home behaviour)
├── category        text   — custom field: categories of the chosen type
│                            empty = every category of that type
├── style           select — cards | showcase | panel | compact | list
│                            (default 'cards'), the layout for this fragment
├── heading         text   — replaces the category heading; shown when `category` is set
└── note            text   — replaces the default subtitle; shown when `category` is set
```

- **A block with no scope shows everything**, which keeps the onboarding starter
  block on the Home page working without a rewrite.
- **A block scoped to a type** shows every category of that type in one style. Its
  headings default to the category labels.
- **A block scoped to one category** is the finest fragment: it carries that
  category's heading and note. Stacking these reproduces today's page exactly,
  including four different layouts.
- **Several types in one block** is not offered: add another block. Page order is
  block order, so this is the same act with native reordering, duplication and
  deletion instead of a custom array UI.
- **The gallery is not a block field.** It is read from the matching commission
  section (`sections[].images`), so there is exactly one upload site per image set.
- **`category` needs a custom select component** filtered by the chosen type
  (options are tenant data, not a static enum). Precedent for a tenant-data field:
  `HeroRoundTypeField`; for a block-level custom select: `SectionIconSelectField`.

The field is `style`, not `layout`: `layout` on a block is already the hidden
per-element geometry JSON written by live preview (`PagesBlocksField.tsx`) and read by
the hero/carousel blocks, and `starter-block-layout.int.spec.ts` asserts
`commissionPricing` has no `layout` of its own.

**Previewing one block shows one block.** The editor's open block drives a live-preview
filter that used to match on block *type* — harmless while a type appeared once per
page, wrong the moment the Prices page held several fragments of the same type.
Isolation now resolves an identity in order: row id, then row index (the moment after
duplication, before Payload assigns an id), then type (a preview restored from a
`?preview=<type>` URL). Nothing matching — a deleted block, a stale selection — shows
the page rather than a blank one. The in-preview picker lists each row separately and
names same-type fragments by their scope (`Commission Pricing · backgrounds`).

---

## 4. Route and renderer

- Add `PriceListBlock` to the `blocks` list in `Pages.ts`.
- `/prices` renders the page's blocks only; the direct `<PriceList>` above them and
  the filter that removed `commissionPricing` from `customBlocks` are deleted.
- `BlocksRenderer` resolves each `commissionPricing` block against the pricing payload: scope
  → the matching categories, `style` → each section's layout, `heading`/`note` →
  overrides when the block names one category. It then renders `PriceList` with that
  resolved section list.
- `PriceList` keeps its five layouts, the "Request a slot" shortcut and the default
  subtitles. It gains a block/embedded variant so several fragments on one page do
  not each render the page-level container, ambient glow and `pb-40` — those stay on
  the route, once.
- A block whose scope matches no priced category renders nothing (as tiers without
  items do today). The Pages editor shows that state so it is not mistaken for a bug.

---

## 5. The `fetchPricing` split

One array currently serves two audiences: the prices page's presentation and the
form's category galleries. Once `layout` no longer means "visible", those must split:

- **`pricingSections`** becomes every category, in configuration order, carrying
  `categoryKey`, `commissionTypeKey`, `sectionKey`, `label`, `selectable`, and
  resolved `images` — no `layout`, no `pricesOrder` ordering. The form, the
  open-round cards and the block all read this.
- **Legacy presentation** is read directly from Commission Settings by the migration
  and by the follow-up deletion. Nothing at request time depends on it after the flip.

Removing the filter without this split would hide galleries for categories that are
not on the page. `open-round-cards.ts` already documents the expectation —
"categories with no prices-page layout follow in configuration order" — so this aligns
the data with a contract the card builder was written for.

---

## 6. Removing Appearance from Commission Settings — exact scope

Delete (same release as the flip):

- `CategoryCard.tsx` — the `Appearance` disclosure (`cs-appearance-*`).
- `CategoryWizard.tsx` — the `StyleStep`; `category-wizard.ts` draft `style` and
  `DEFAULT_CATEGORY_STYLE`; `CategoryStylePreview.tsx`. The wizard becomes
  `name → form`, and the category gallery uploader moves into the final step, so a
  category can still be created with artwork.
- `types.ts` — `CATEGORY_LAYOUT_OPTIONS`, `layoutBadgeLabel`, `layoutShows*`,
  `CATEGORY_WIZARD_STYLE_OPTIONS`. The style list moves next to the block definition.
- `CommissionSettingsAdminView.tsx` — load, save, field-update and default paths for
  `layout`/`heading`/`subtitle`/`pricesOrder`.
- `settings-helpers.ts` — the same four fields in the dirty snapshot.
- Templates and creation: `commission-type-templates.ts`, `default-preset-types.ts`,
  `create-commission-type.action.ts` (`layout`, `pricesOrder`).
- Seeds: `seedGlobals.ts` (4 studios) and `api/seed/route.ts` (4) — they write section
  layouts today; they must seed `commissionPricing` blocks on the Prices page instead (§7).
- Tour copy: `curriculum.ts` — "Your tiers become the price sheet on /prices
  automatically" and "Your /prices page stays empty until the first tier exists".

**Columns dropped in the same change.** The earlier plan kept
`layout`/`heading`/`subtitle`/`pricesOrder` for one release as a rollback cushion.
They were dropped instead (`20261205_140000_drop_category_appearance_fields`): by the
time the Appearance panel was removed nothing read them, `heading`/`subtitle` had
already been copied onto the blocks by the data migration, and a column nothing writes
is a rollback that restores no data — only the illusion of one.

**Replacement affordance — the page-status line.** The Appearance disclosure's slot on
the category card is a read-only status: *"On Prices · this category, shown as Big
cards"* or *"Not on a page yet — add a Commission Pricing block in Pages to show it."*
It is read from the pages' blocks by `getCommissionPricingPlacement`, not inferred from
anything stored on the category, and it renders nothing until that read answers — an
unknown placement is not a missing one. This answers the original confusion directly:
the settings screen states which page a category is on instead of implying every
category is on it. It stays out of the header — an earlier "View Prices" button was
deliberately removed from the sticky bar.

**Artwork became unconditional.** With no layout on the category, the gates that hid
the image pickers went too: `layoutShowsCategoryImages` limited the gallery to one
layout and `layoutShowsItemImages` limited per-tier artwork to another, while the
request form reads both for every category. Both pickers now always render, and the
block decides what a page presents.

---

## 7. Sequencing — the flip is atomic

1. **Block (no behavior change).** Real fields, `Pages.ts` entry, renderer + resolver,
   and a block data-need classification test. `/prices` still auto-renders.
2. **Schema migration.** Creates `pages_blocks_price_list` and its style enum, plus
   the `pages` relationship rows Payload needs. Generated from
   `payload generate:db-schema`, not hand-written.
3. **Data migration.** For every page holding a `commissionPricing` block (the Prices page and
   the onboarding Home block): read the studio's Commission Settings, and replace the
   block with one block per currently presented category, in `pricesOrder` order,
   carrying `layout → style`, `heading`, `subtitle → note`. Idempotent: skip pages
   whose blocks already carry a scope. Renumber `_order` so surrounding blocks keep
   their positions.
4. **Flip.** `/prices` renders blocks only; `fetchPricing` splits per §5; seeds write
   fragment blocks.
5. **Remove Appearance** (§6) — UI, wizard, dirty fields, templates. Columns stay.
6. **Follow-up release.** Drop the four columns with a migration.

Steps 3–5 belong to one release: shipping 5 without 3 empties every studio's prices
page, and shipping 4 without 5 leaves two editors for the same look.

**System-context writes.** The data migration updates pages with the Local API and no
session user. Two hooks had to hold up under that: `enforcePageTypeRules` queried the
studio's pages with access applied, and `getPages` swallows the resulting 403 into an
empty result — so the "only one Prices page" check silently did nothing and logged an
error. It now bypasses access when there is no session user (trusted system writes)
and keeps it applied for signed-in callers. The migration also names each page's
`tenant` in the update, because `associateTenant` fills an empty tenant from the
request, and a migration request has no host.

---

## 8. Seeds, tour, tests

**Seeds.** `seedGlobals.ts` and `api/seed/route.ts` seed one block per existing
section (four for the demo studio), preserving order, style, heading and note. A fresh
studio's page matches today's output exactly. `createDefaultPagesForTenant` seeds a
single unscoped `commissionPricing` block on a new studio's Prices page, so onboarding still
opens with a working price sheet (it renders nothing until a tier exists); splitting
it into fragments is the artist's edit, made in Pages.

**Tour.** Rewrite the two `pricing-tiers` tips and the `prices-faq` step to point at
the blocks: tiers still feed the sheet, but the page's shape lives in the Pages editor.
`docs/setup-tour-content-plan.md` carries the same claim and must move with it.

**Tests.** Retire the appearance pins in `commission-settings-mobile.int.spec.ts`
(`cs-appearance-*`), `category-wizard.int.spec.ts`, `category-wizard-flow.int.spec.ts`.
Add unit coverage for the scope resolver (no scope / type / type+category / unknown
keys / heading-note overrides), and integration coverage for: block field shape;
route renders blocks only; `pricingSections` includes every category; the block data
need.

---

## 9. Risks

- **An empty scope shows more than the artist expects.** A block added with no scope
  shows every priced category; the admin field descriptions say so, and scoping is
  one select away.
- **A scoped block hides new categories.** If a block names a type, new categories of
  that type appear automatically; if it names a single category, they do not. That is
  the intended distinction, stated in the field description.
- **Duplicated blocks show duplicated prices.** Allowed deliberately (two fragments,
  two places); a page with the same category twice is visible in the editor.
- **Media caveat**: gallery swaps can lag in live preview until save — existing,
  documented behavior, not introduced here.
- **Rollback**: columns retained one release; the data migration is additive and
  idempotent (it skips a page that already carries a scoped block), and re-running the
  old code still renders from those columns.

---

## 10. Implementation status (2026-12-04)

Shipped: the block and its scope picker, the Pages registration, the renderer +
resolver, the `fetchPricing` split, `/prices` rendering blocks only, the schema and
data migrations, seed fragments, and the start-of-life block in `createDefaultPages`.
`yarn migrate` on the test DB applied both migrations; the only error it logged was the
system-context access failure described in §7, fixed in the same pass with a spec.

Shipped with it: §6 (Appearance removal) and the column drop. Commission Settings no
longer offers a style, heading, note or position for a category; the wizard is
`name → form` with the artwork picker on the last step; the templates and preset types
carry no presentation; and the tour copy names the block instead of claiming the page
composes itself.

Renamed after the first migration run: `priceList` → `commissionPricing`, table
`pages_blocks_price_list` → `pages_blocks_commission_pricing`. `20261204_190000` now
creates the final names (so a fresh database never sees the old ones) and
`20261204_200000` renames an already-migrated database in place, carrying its rows,
order and page assignments across.

---

## 11. Acceptance criteria

- `/prices` renders only from page blocks; no `layout`-driven filtering anywhere.
- A fresh studio seeded by the fixtures renders the same sections, order, styles,
  headings and notes as before the change.
- Commission Settings has no appearance controls and no layout in its dirty check.
- Tier and category artwork uploads work regardless of style; the form still shows
  tier-first, gallery-second previews for categories that are not on the page.
- The category wizard still lets an artist attach artwork at creation.
- Tour copy no longer claims the page composes itself.

---

## 12. What this does not do

- It does not move prices out of Commission Settings, and it does not add page-level
  drafts.
- It does not make the block the source of category artwork or `selectable`.
- It does not make the workflow checklist per commission type; it stays one studio
  template, and that remains a separate schema decision.
- It does not touch the type/rounds/checklist information architecture. If settings
  later become one workspace per commission type, the page-status line from §6 lives
  on the type page, and the blocks stay the single place that decides what the page
  shows.

---

## Appendix A — Earlier analysis retained (2026-10-13)

**The three data models.** *A — the block owns sections and tier items* was rejected:
it duplicates the charging source of truth, and a second block instance on another
page would hold a copy of the prices that drifts. *B — the block is presentation;
Commission Settings stays the source* is the model adopted here. *C — status quo* was
rejected because the preview and reuse wins are real.

**Live preview reality.** Pages already carry `livePreview` (mobile/tablet/desktop)
and `BlocksRenderer` streams block fields through `useBlocksLivePreview` on keystroke.
Media swaps and server-resolved artwork can lag until save — a documented caveat, not
new work. No Payload drafts are involved; server-rendered draft previews would be a
separate project and are not required by this decision.

**Where this revision differs from the original proposal.** (1) A page is built from
**fragment blocks** — one commission type or one category each — rather than one block
holding an internal section list. (2) Array/block order replaces `pricesOrder`. (3)
There is no permanent auto-render or fallback: migration precedes deploy, and an empty
page is explicit. (4) The removal of Appearance from Commission Settings is part of
this decision. (5) Category galleries and tier artwork are explicitly out of scope for
the move.
