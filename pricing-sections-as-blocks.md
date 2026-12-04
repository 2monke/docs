---
status: plan
collections: [commission-settings, media, pages, queue, studios]
features: [pricing, studios]
reviewed: true
decided: 2026-12-04
---

# Pricing Sections as Page Blocks — Decision & Implementation Plan

**Status:** DECIDED 2026-12-04. This revision supersedes the 2026-10-13 proposal in two
places: the route fallback is now a **one-release migration window**, not a permanent
model, and `pricesOrder` is replaced by block array order. Everything the earlier
analysis established about the charging pipeline still holds (Appendix A).

**The decision:** pricing *presentation* moves onto the Prices page as a `priceList`
block. Commission Settings keeps the prices themselves and the artwork. The
auto-composed page and the Appearance controls inside a commission type are removed
in the same release, after a migration has written the block for every studio.

---

## 1. Why — the page composes itself invisibly

`/prices` has no configurable surface of its own. It is assembled by the route from
Commission Settings through three implicit rules:

1. **Category style is a visibility switch.** `fetchPricing` keeps only sections whose
   `layout` is a non-empty string (`studios.cache.ts`). An artist clearing "Category
   style" hides the section — there is no control labelled *hide*.
2. **Position is a hidden sort key.** `pricesOrder` orders the combined list; the
   artist's mental model is page order, and there is nothing on the page to reorder.
3. **Categories are nested inside types but compete on one page.** A category added
   under "Emotes" is not obviously competing for space with one under "Illustration".

The two failure modes this produces: "I added a category — why isn't it on my
page?" and "why is this section at the bottom?".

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
`BLOCK_DATA_NEEDS` already maps `priceList → ['pricing', 'activeSprints']`, and
`BlocksRenderer` already has the case. The data plumbing exists; the editable surface
was never built.

---

## 2. What moves, what stays

| Concern | Today | After |
| --- | --- | --- |
| Section visibility / order | `layout` non-empty + `pricesOrder` | Membership and order in the block's `sections` array, or `mode: 'all'` |
| Layout, heading, note | `sections[].layout/heading/subtitle` | Block section fields |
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

## 3. The block

Reuse the `priceList` slug — the renderer case, thumbnail and data-need row already
exist. Real fields, all read by the renderer:

```ts
priceList (block)
├── title          text            — optional heading above the list
├── mode           select          — 'all' (default) | 'selected'
├── layout         select          — default layout for categories (default: 'cards')
└── sections       array           — only when mode = 'selected'
    ├── categoryKey        text    — custom field: the studio's categories, grouped by type
    ├── commissionTypeKey  text    — disambiguates a key reused by two types
    ├── layout             select  — optional override of the block default
    ├── heading            text    — defaults to the category label
    └── note               text    — the old "Prices page note"
```

- **`mode: 'all'` preserves the property artists rely on today**: a priced category
  appears without being added anywhere. New categories show up automatically.
- **`mode: 'selected'`** is for a page that shows a subset, in a chosen order. Array
  order is render order; drag-to-reorder replaces `pricesOrder`.
- **The gallery is not a block field.** It is read from the matching commission
  section, so there is exactly one upload site per image set.
- **`categoryKey` needs a custom select component** (options are tenant data, not a
  static enum). Precedent: `SectionIconSelectField` on `sectionedContent`.

Open question to settle in P1: section identity should be `{commissionTypeKey,
categoryKey}` for the gallery and the picker, even though `pricingTiers` keys only on
`categoryKey` — today two types that reuse a section key already share one price
dictionary, and the block should not make that ambiguity more visible than it is.

---

## 4. Route and renderer

- Add `PriceListBlock` to the `blocks` list in `Pages.ts`.
- `/prices` renders the page's blocks and stops rendering `<PriceList>` directly;
  `prices/page.tsx` drops the filter that removes `priceList` from `customBlocks`.
- `BlocksRenderer` passes the block itself to `PriceList` (mode, sections, default
  layout) and resolves each section against the pricing payload: items from
  `pricingTiers`, gallery/`selectable` from `pricingSections`.
- `PriceList`'s rendering contract is otherwise unchanged — the five layouts, the
  "Request a slot" shortcut, and the default subtitles all stay.
- Empty state: a Prices page with no `priceList` block shows nothing to visitors and
  an instructive line in the Pages editor ("This page has no price list — add one").
  That is the explicit replacement for the invisible auto-render.

**Fallback window.** While the migration runs, `/prices` prefers a `priceList` block
when present and otherwise renders the legacy auto-composed list from the still-stored
`layout`/`pricesOrder` columns. This is a compatibility shim with a deletion date, not
a supported configuration: the follow-up release removes the auto path, the filter in
`fetchPricing`, and the columns together.

---

## 5. The `fetchPricing` split (the detail that makes the removal safe)

One array currently serves two audiences: the prices page's presentation and the
form's category galleries. Once `layout` no longer means "visible", those must split:

- **`pricingSections`** becomes every category, in configuration order, carrying
  `categoryKey`, `commissionTypeKey`, `sectionKey`, `selectable`, and resolved
  `images` — no `layout`, no `pricesOrder` ordering. The form, the open-round cards
  and the block all read this.
- **Legacy presentation** is derived separately from the stored `layout`/`pricesOrder`
  and used only by the fallback branch. It disappears with the columns.

Removing the filter without this split would either hide galleries for categories off
the page (today's behavior, and a latent bug) or make the legacy branch render every
category. `open-round-cards.ts` already documents the post-change expectation —
"categories with no prices-page layout follow in configuration order" — so this aligns
the data with a contract the card builder was written for.

---

## 6. Removing Appearance from Commission Settings — exact scope

Delete (same release as the flip):

- `CategoryCard.tsx` — the `Appearance` disclosure (`cs-appearance-*`).
- `CategoryWizard.tsx` — the `StyleStep`; `category-wizard.ts` draft `style` and
  `DEFAULT_CATEGORY_STYLE`; `CategoryStylePreview.tsx`.
- `types.ts` — `CATEGORY_LAYOUT_OPTIONS`, `layoutBadgeLabel`, `layoutShows*`,
  `CATEGORY_WIZARD_STYLE_OPTIONS`. The layout list moves next to the block definition.
- `CommissionSettingsAdminView.tsx` — load, save, field-update and default paths for
  `layout`/`heading`/`subtitle`/`pricesOrder`.
- `settings-helpers.ts` — the same four fields in the dirty snapshot.
- Templates and creation: `commission-type-templates.ts`, `default-preset-types.ts`,
  `create-commission-type.action.ts` (`layout`, `pricesOrder`).
- Seeds: `seedGlobals.ts` (4 studios) and `api/seed/route.ts` (4) — they write section
  layouts today; they must seed a `priceList` block on the Prices page instead (§7).
- Tour copy: `curriculum.ts` — "Your tiers become the price sheet on /prices
  automatically" and "Your /prices page stays empty until the first tier exists".

**Keep the columns for one release.** The settings fields stop being written and
rendered, but `layout`/`heading`/`subtitle`/`pricesOrder` remain in the database so a
code revert is a rollback, not a data restore. A follow-up migration drops them.

**Replacement affordance — the page-status line.** The Appearance disclosure's slot on
the category card becomes a read-only status: *"On Prices: Big cards"* or *"Not on the
Prices page — add it"*, linking to the Prices page editor. This is what answers the
original confusion directly: the settings screen states which page a category is on
instead of implying every category is on it. It stays out of the header — an earlier
"View Prices" button was deliberately removed from the sticky bar, and that decision
stands.

---

## 7. Sequencing — the flip is atomic

1. **Block (no behavior change).** Real fields, `Pages.ts` entry, renderer wiring, and
   a data-need classification test. `/prices` still auto-renders.
2. **Migration.** For every studio, write a `priceList` block onto the Prices page
   from the current presented sections, in `pricesOrder` order, carrying layout,
   heading and note. Idempotent: skip a page that already has a `priceList` block.
   Any existing `priceList` block on another page (the onboarding starter pattern
   puts one on Home) is filled the same way so its look does not change.
3. **Flip.** `/prices` prefers the block; keep the legacy branch for this release.
   Split `pricingSections` per §5. Update seeds to write the block.
4. **Remove Appearance** (§6) — UI, wizard, dirty fields, templates. Columns stay.
5. **Follow-up release.** Delete the fallback branch, the legacy presentation
   derivation, and the four columns/migration.

Steps 2–4 belong to one release: shipping 4 without 2 empties every studio's prices
page, and shipping 3 without 4 leaves two editors for the same look.

---

## 8. Seeds, tour, tests

**Seeds.** `seedGlobals.ts` and `api/seed/route.ts` should seed `mode: 'selected'`
with the four existing sections (cards / showcase / panel / compact, their headings
and order), so a fresh studio's page matches today's output exactly. The onboarding
starter pattern's Home block needs no change: with no fields it defaults to
`mode: 'all'` and renders the same list as a second door.

**Tour.** Rewrite the two `pricing-tiers` tips and the `prices-faq` step to point at
the block: tiers still feed the sheet, but the page's shape lives in the Pages editor.
`docs/setup-tour-content-plan.md` carries the same claim and must move with it.

**Tests.** Retire the appearance pins in `commission-settings-mobile.int.spec.ts`
(`cs-appearance-*`), `category-wizard.int.spec.ts`, `category-wizard-flow.int.spec.ts`.
Add: block field shape; block → `PriceList` resolution for `all` and `selected`;
route prefers the block; legacy fallback (deleted with it); `pricingSections` includes
unpresented categories; starter-block-layout no longer asserts `priceList` has no
layout.

---

## 9. Risks

- **A selected-mode block hides a new category.** Mitigated by the status line in
  §6; `mode: 'all'` is the default precisely to keep auto-appearance.
- **Two ways to render during the window.** Timeboxed to one release and tracked by
  the phase list; a permanent fallback is the failure mode this revision exists to
  avoid.
- **A deleted block empties the page.** Acceptable because it is explicit and
  undoable; the Pages editor empty state must say so.
- **Media caveat**: gallery swaps can lag in live preview until save — existing,
  documented behavior, not introduced here.
- **Rollback**: columns retained one release; migration is additive and idempotent.

---

## 10. Acceptance criteria

- `/prices` renders only from page blocks; no `layout`-driven filtering anywhere.
- Commission Settings has no appearance controls and no layout in its dirty check.
- Tier and category artwork uploads work regardless of layout, and the form still
  shows tier-first, gallery-second previews for categories that are not on the page.
- A studio created by the seeds renders the same sections, order and layouts as
  before the change.
- Tour copy no longer claims the page composes itself.
- The follow-up release's deletion list is written down before the flip ships.

---

## 11. What this does not do

- It does not move prices out of Commission Settings, and it does not add page-level
  drafts.
- It does not make the block the source of category artwork or `selectable`.
- It does not make the workflow checklist per commission type; it stays one studio
  template, and that remains a separate schema decision.
- It does not touch the type/rounds/checklist information architecture. If settings
  later become one workspace per commission type, the page-status line from §6 lives
  on the type page, and the block stays the single place that decides what the page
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

**Where this revision differs from the original proposal.** (1) The route fallback is
a deletion-dated migration shim, not a supported permanent model. (2) Array order
replaces `pricesOrder`; the number field disappears with the columns. (3) A single
block with `mode: 'all' | 'selected'` replaces "one block instance per category
section". (4) The removal of the Appearance controls from Commission Settings is part
of this decision rather than an optional P2. (5) Category galleries and tier artwork
are explicitly out of scope for the move.
