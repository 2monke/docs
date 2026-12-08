---
status: plan
collections: [commission-settings, sprints, queue, pages]
features: [commissions, pricing, studio-settings]
reviewed: false
decided: 2026-12-05
---

# Commission Settings — one offering, three layers

**Status:** PLAN. Nothing implemented.

**The ask:** replace the three tabs (Types & Pricing / Rounds / Checklist) with a list
of commission offerings. An artist picks one or creates one, sets its fields, chooses a
workflow (own or inherited), then plans its round — "matryoshka style", each layer
opening into the next.

---

## 1. Why the tabs feel complicated

They are not three views of one thing. They are three **different objects** presented
as peers:

| Tab | What it actually is | Saved by |
| --- | --- | --- |
| Types & Pricing | fields on the `commission-settings` document | the sticky Save bar |
| Rounds | separate `sprints` documents | immediate action calls |
| Checklist | one array on the same settings document | the same Save bar |

So a tab change also changes what "Save" means, which object you are editing, and
whether leaving loses work. On top of that the three tabs answer questions in an order
the artist does not think in: they think *"Illustration — what does it cost, how do I
make it, when can people book it?"*, not *"where does the type catalog live"*.

The live evidence for the confusion is already in the code: `toggleCommissionsOpen`
answers a missing round with *"Plan a commission round with at least one commission
type in Commission Settings → Rounds"*, and the round drawer grew a "create a type from
a template" escape hatch because the type lives somewhere else. Two dead ends that exist
only because the objects were split across tabs.

**The model that fixes it:** an offering (one commission type) owns its three layers —
offer, workflow, round. The landing screen is the list of offerings. Tabs disappear;
layers replace them.

---

## 2. The shape

```
/admin/commission-settings                     ← offerings list (the landing)
  ├─ + New commission type                     ← wizard, 3 steps
  ├─ Studio defaults                           ← slots, per-customer limit, default workflow, AI rules
  ├─ All rounds                                ← the existing rounds panel, one click away
  └─ [Illustration]                            ← one card per offering
        ├─ 1 · Offer      prices, categories, artwork, estimator rules
        ├─ 2 · Workflow   inherit the studio workflow or write one for this type
        └─ 3 · Round      plan it, or open it now
```

Every card is the same doll. New offerings walk through the three layers in order;
existing ones open at the layer that needs attention, and every layer stays reachable
from the stepper.

---

## 3. Landing — the offerings list

```
Commission Settings
One card per thing you sell: what it costs, how you make it, and when it opens.

[ + New commission type ]

Your offerings

┌────────────────────────────────────────────────────────────────┐
│ Illustration                                       Open slots   │
│ 3 categories · €35 – €150                                      │
│ Studio workflow · Live: Autumn batch                Edit  →     │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ YCH                                                Slot map     │
│ No prices yet — slot prices live on the round                  │
│ Studio workflow · No round             Next: plan a round →    │
└────────────────────────────────────────────────────────────────┘

──────────────────────────────────────────────────────────────────
Studio defaults    5 slots · 1 per customer · 4-step workflow   Edit →
All rounds         2 live · 1 planned                            Open →
```

**Card anatomy** — four lines at most:

1. **Name + slot-style chip.** `Open slots` / `Slot map` (the existing YCH distinction,
   named rather than hidden).
2. **Offer summary.** `3 categories · €35 – €150`, or `No prices yet`. A seat type says
   its prices live on the round instead of showing a misleading "no prices".
3. **Workflow + round state.** `Studio workflow · Live: Autumn batch`. This is the
   sentence the tabs could never say: both layers on one line.
4. **One action.** `Edit →` for a complete offering; the *next unfinished layer* for an
   incomplete one (`Next: add prices →`, `Next: plan a round →`).

The bottom two rows are destinations, not tabs: **Studio defaults** (the studio-wide
values that have no offering of their own) and **All rounds** (campaigns span types, and
"what is live right now" is a real question a card list cannot answer alone).

**Empty state.** With zero offerings the list is not shown. The landing renders the
starter picker instead: three preset cards (Illustration, YCH, Emotes) each stating what
it creates — *"Illustration — 3 categories, 9 sample prices"* — plus **From scratch**.
Picking one opens the wizard at step 1, prefilled. Same component the "New commission
type" button opens; the empty state is just its largest size.

**Order.** Array order, which is the order the type selector bar had. Drag-to-reorder is
a later phase; P1 keeps the stored order and shows it honestly.

---

## 4. The wizard — three questions

Shared chrome: `‹ All offerings` back-link, offering name as the page title, the
slot-style chip, and a stepper.

```
Illustration                                        Open slots
(1) Offer ─────── (2) Workflow ─────── (3) Round
```

- Current step: ring + bold label + `aria-current="step"`.
- Completed steps: filled with a check, clickable (jump back).
- Future steps: muted, not clickable — you cannot skip a layer that has not been saved.
- Mobile: three dots + `Step 1 of 3 · Offer`; labels collapse, the text carries the name.
- No colour-only state: the check and `aria-current` carry it too.
- Step change: 180 ms horizontal slide in the direction of travel, disabled under
  `prefers-reduced-motion` (the tab panel already does this; keep the grammar).
- Focus moves to the step's **question heading** (`tabIndex={-1}`), so the artist reads
  the question before tabbing into the first field.

### Step 1 — Offer

> **What are you selling, and for how much?**

```
Basics
  Type name        [ Illustration                    ]
  Slot style       ● Open slots   ○ Slot map (YCH, adoptables)   ← read-only once created

Prices
  ┌ Drawing Tier · 3 prices · €35 – €95                        ⌄ ┐   ← collapsed by default
  │   Headshot / Icon        €35      Add photo                 │
  │   Half Body              €60      Add photo                 │
  │   Full Body              €95      Add photo                 │
  └ + Add price item                                           ┘
  ┌ Backgrounds · 2 prices · €0 – €40                          ⌄ ┐
  └ + Add category                                               ┘

Estimator (optional)  ▸ Pricing rules                            ← collapsed
```

- **One category expanded at a time.** Today every category renders its full tier list,
  which is why the screen is a wall. A one-line summary (`name · count · range`) with a
  chevron keeps the step scannable; the open one shows the tier rows exactly as they are
  now, including drag order, artwork and the "Add price item" button.
- **Everything that is already built stays built.** This step is the current
  `CommissionTypesTab` content minus the type selector bar and the "add type" affordances
  — no new tier editor, no new artwork uploader.
- **Slot style** is set at creation and read-only afterwards, for the reason the current
  editor already documents: switching a live type's mode would silently change what its
  rounds sell.

Primary action: **Save & continue**. It writes the settings document, then advances.
A failed save keeps the artist on the step with the existing `describeSaveFailure` copy
— never a silent advance.

### Step 2 — Workflow

> **How do you make it?**

Two cards, one preselect:

```
┌─────────────────────────────┐  ┌─────────────────────────────┐
│ ● Use the studio workflow   │  │ ○ Customize for this type   │
│   Sketch 25% · Line 25%     │  │   Steps and weights written │
│   Color 25% · Render 25%    │  │   for this offering only    │
│   Edits here apply to every │  │   The studio default stays  │
│   offering that inherits.   │  │   untouched.                │
└─────────────────────────────┘  └─────────────────────────────┘
```

- Choosing **custom** opens the existing `ChecklistTab` editor inline (weights, add,
  remove, distribute evenly). Nothing new is designed here — only where it lives.
- The studio workflow card shows the actual steps and a link to **Studio defaults** for
  editing them. That link is what replaces the third tab.
- Continue is always enabled: the default is a valid answer, so the step is a choice,
  not a gate. It still saves, because the choice is a stored field.

### Step 3 — Round

> **When should people be able to book it?**

```
Round name       [ Autumn batch                    ]
Opens            [ 12 Dec 2026 ]   Closes [ 10 Jan 2027 ]      ← optional
Slots            [ 5 ]             Per customer [ 1 ]
Selling          Illustration                                   ← pre-bound, shown not asked
Review existing rounds for this offering
  ● Autumn batch · live · 3/5 slots                             Manage →
```

- **The type binding is shown, not asked.** The wizard arrived from a type, so the round
  is created with `commissionTypeKeys: [type.key]`. The rounds panel remains the place
  to bind more types to one campaign.
- **Two ways to finish**, because both are real intents:
  - **Open it now** (primary) — creates the round active and accepting.
  - **Plan it** (secondary) — creates it as upcoming; the artist opens it later from the
    rounds panel or the "Open commission" dashboard action.
- **Not yet** skips. The offering is saved; the card shows `Next: plan a round →`.
- If the type already has a live round, step 3 opens with that round's status and
  **Manage →** instead of a create form. The wizard does not invite a duplicate campaign.

**Completion panel** after the round is written:

```
Illustration is live.
[ Share the application form ]  [ View the prices page ]  [ Done ]
```

`Share` reuses the rounds panel's existing share logic (`liveUrl` → `/apply?round=…`),
including its refusal when the studio address has not resolved.

---

## 5. Save model — one primitive, stated honestly

| Action | Writes | On failure |
| --- | --- | --- |
| Sticky header **Save** | settings document | stays, toast, no advance |
| Step 1 / 2 **Save & continue** | settings document, then advance | stays on the step, message near the button |
| Step 3 **Open / Plan** | a new `sprint` (round actions, immediate) | stays on the step, toast |
| Step 3 **Not yet** | nothing more | returns to the list |

Two rules make this predictable:

1. **The header Save never advances.** It is the same save the doc has today.
2. **A round cannot be created against unsaved type edits.** Step 3 is only reachable
   after step 1 has been saved, because the round binds a type key that must exist in
   the stored document. That is enforced by the stepper, not by a warning.

The mobile dock (`AdminMobileSaveDock`) is hidden inside the wizard, where each step has
its own primary button — the same treatment the rounds tab gets today. The leave guard
(`AdminLeaveGuard`) keeps working off the existing dirty snapshot.

---

## 6. Routing

One custom view, query-driven state — Payload custom views render at a fixed path, and
query parameters are what the tour and dashboard already use.

```
/admin/commission-settings                        list
/admin/commission-settings?view=rounds            all rounds
/admin/commission-settings?view=defaults          studio defaults
/admin/commission-settings?type=<key>             offering, step 1
/admin/commission-settings?type=<key>&step=workflow
/admin/commission-settings?type=<key>&step=round
/admin/commission-settings?type=<key>&step=round&new=1   opens the create form
```

- **`type` is the stable key, never an array index** — a link survives reordering and
  renaming a label.
- **Legacy deep links keep working** through one resolver, because they exist in three
  places today: `?tab=tiers` → list, `?tab=rounds` → `view=rounds`,
  `?tab=checklist` → `view=defaults`. `useTabFromQuery` is retired; its subtle
  "query drives the tab only when it changes" behaviour is no longer needed once the
  URL *is* the state.
- Back and forward work because every layer is in the URL. That is a real improvement
  over the tabs, where a layer change was invisible to the browser.

---

## 7. Data model — the one schema change

Step 2 only tells the truth if a workflow can belong to a type. Today
`checklistTemplate` is one array on the settings document.

```ts
// commissionSettings.commissionTypes[]
workflow: {
  useStudioDefault: true | false      // default true
  checklistTemplate: [{ task, weight }]  // written only when false
}
```

**Resolution order** (one helper, used everywhere):

1. the type's own template, when `useStudioDefault` is false;
2. the studio's `checklistTemplate`;
3. the built-in seven-step checklist (`Sketch … Render`) when the studio never set one.

`seedQueueChecklistFromTemplate` resolves through the queue item's commission:
`queue.commission → commissions.commissionType → settings.commissionTypes[key]`. The
commission is a required relationship on the queue row, so the chain exists; the hook
currently reads only the studio template, which is the one line that changes.

**Migration:** schema only. Every existing type gets `useStudioDefault: true` by
default, so no studio's behaviour changes and no backfill is needed. The studio default
stays exactly where it is — a type that inherits must follow future edits to it.

**Why a boolean and not "empty array means inherit":** an empty array is also what a
half-built custom workflow looks like, and the two states must not be the same value.
The explicit flag is what lets the UI say "inherit" and mean it.

---

## 8. What happens to the current surfaces

| Today | After |
| --- | --- |
| `CommissionTypesTab` | step 1; the type selector bar and its add/delete/preset controls move to the list |
| `CommissionRoundsPanel` | `view=rounds`, unchanged; step 3 embeds its create form pre-bound |
| `ChecklistTab` | step 2 (custom branch) and the defaults panel |
| `CommissionSettingsHeader` | unchanged, minus the step counter's job (the stepper owns it) |
| `CommissionTypesGuideCard` | becomes the empty state's starter picker |
| `useTabFromQuery` | retired, replaced by one URL resolver |
| `DEFAULT_CATEGORY_STYLE`, appearance fields | already gone (2026-12-05) |

**Tour and dashboard links** — three known call sites, all updated in the same change:

- `curriculum.ts`: `pricing-tiers` → list (anchored on the New-type button),
  `slots-and-currency` → `view=rounds`, `queue-workflow` → `view=defaults`
  (anchored on the workflow row), `ai-guidelines` → step 1.
- `DashboardQuickActions`: `?tab=rounds` → the landing (`/admin/commission-settings`).
  It first went to `?view=rounds`; that assumed the artist had already finished the
  offering, so the one dashboard entry point skipped the screen that says what is
  missing. The rounds panel is one click from the list.
- `data-guide-target` anchors keep their names (`pricing-tiers`, `workflow-checklist`,
  `cs-rounds`, `cs-ai-guidelines`, `cs-seat-inventory`) so `tests/int/tour-anchors`
  keeps passing; only their hosts move.

---

## 9. Design — audit first, then composition

**Design read:** a *redesign-preserve* of a multi-step work console for artists, in
Payload's existing admin language, leaning on this repo's `cs-*` primitives and `--ap-*`
tokens. Not a new visual system, and not a marketing surface.

**Dials (calibrated for a work console, not a landing page):**
`DESIGN_VARIANCE 4` (offset, never symmetric; an admin console must stay predictable),
`MOTION_INTENSITY 3` (state transitions only — no scroll choreography in a form),
`VISUAL_DENSITY 7` (artists scan prices; this is closer to a cockpit than a gallery).

The generic baseline of `8 / 6 / 4` is wrong here and is deliberately not used. Two of
the design skills I consulted rule themselves out: the anti-slop skill lists multi-step
wizards and admin panels as out of scope, and the agency-tier skill's section rhythm
(`py-24`+, hero rules, display-font swap) would fight a Payload admin whose chrome is
not ours to restyle. I took their craft rules and their audit discipline, not their
marketing mandates.

### 9.A The audit — what is actually wrong today

These are findings from reading the stylesheet and the components, not impressions.

**A1 · Hardcoded indigo bypasses the studio's accent.** Four places paint
`hsl(241, 67%, 67%)`, `#8b5cf6` and `#6366f1` literally:
`CommissionTypeSelectorBar.tsx:242`, `CommissionTypesTab.tsx:419`,
`ChecklistTab.tsx:136`, and the slider palette in `ChecklistWeightSlider.tsx`. The admin
is themeable per studio and the token contract ratchet watches the stylesheet, yet these
four ignore it — a studio with a green brand gets an indigo commission screen.

**A2 · Card inside a card at the same radius.** `.cs-card`, `.cs-single-card` and
`.cs-category-card` all use `--ap-radius-xl`, and the category cards render *inside* the
type card. Nested containers with identical radius and identical borders read as one
flat surface with extra lines. Only the ≤768px flattening hides it, so desktop is the
worse case.

**A3 · One wall, no hierarchy.** A type with four categories renders four full tier
tables, each with its own drag handle, artwork strip and add button. The screen has no
summary level, so "what do I charge for Backgrounds" costs a full-page scan.

**A4 · Loading is a spinner.** `CommissionSettingsAdminView` renders a `RefreshCw` spin
plus "Loading Commission Settings…". A skeleton shaped like the offering list says what
is coming and avoids the layout jump when it arrives.

**A5 · 658-line component, 24 inline style objects.** `CommissionTypesTab.tsx`. Not a
visual defect by itself, but it is why A2 and A3 are hard to fix in place.

**What is already right and must not regress:** prices are `font-variant-numeric:

tabular-nums` in five places, focus rings come from `--ap-focus-ring`, the radius ladder
(`ap-radius-xs … 5xl`) exists, and `ap-card` / `ap-control` are real primitives. The
primitives are good; the composition is the problem.

### 9.B The fixes these findings imply

- **A1 → `var(--ap-accent-*)` everywhere.** One accent, from the studio's token. Semantic
  states keep their own colours (success / warning / danger); nothing else introduces a
  hue. The four literal values are deleted in the same change that builds the list, so
  the new screen never ships the old leak.
- **A2 → a documented radius ladder, applied by role, not by eye:**
  outer container `--ap-radius-xl`, inner rows and inputs `--ap-radius-md`, chips and
  badges `--ap-radius-xs`. Category rows lose their card: inside an offering they become
  hairline-separated rows, which is what removes the card-in-card.
- **A3 → the summary row.** One line per category (`name · count · range`) with the tier
  table behind a disclosure. This is the single biggest legibility win on the screen, and
  it is why A3 is worth doing before the wizard chrome.
- **A4 → three skeleton offering cards** matching the final card's height, so the list
  does not jump when data lands.
- **A5 → the step components are new files.** `CommissionTypesTab` is not edited into a
  wizard; the step 1 view is composed from the same handlers with its own file. The old
  component is deleted when its last host goes.

### 9.C Composition rules for the new screens

- **Cards earn their place.** The offering card is the only elevated container on the
  landing; its categories are rows. Grouping inside a screen uses hairlines and spacing
  before borders.
- **Hierarchy by weight and size, not by boxes.** The offering name is the loudest thing
  in its card; the summary line is quieter; the action is the only coloured element.
- **Numbers align.** Every price range and slot count uses `tabular-nums`, so a column of
  offerings can be scanned down.
- **One accent.** The studio's accent marks exactly one thing per surface: the step's
  primary action. Completed steps get a check in the same accent, not a second colour.
- **States are designed, not defaulted.** Each list card has three states (complete,
  needs-a-layer, just-created); each step has loading, empty and save-failure copy; the
  round step has "no rounds yet" and "already live".
- **Motion is state change only.** 180 ms slide between steps, 120 ms row disclosure, both
  disabled under `prefers-reduced-motion`. No scroll reveals, no entrance choreography in
  a screen an artist uses weekly.
- **Copy is plain and specific.** No "Elevate", "Seamless", "Unleash"; no exclamation
  marks; no "Oops". Errors say what happened and what to do: "Could not save the
  offering. Your edits are still here." The copy audit runs over every visible string
  before the phase is called done.

### 9.C.i Accent and action shapes, after the design boards (2026-12-05)

Two corrections came from looking at the boards rather than the code.

**The accent was the storefront's, not the admin's.** The boards' buttons sample
`#8c48b0` / `#9444c4` / `#8040a0`; the admin was pinned to the platform plum
`#50324C`, half the chroma at the same lightness. Beside the boards every button read
as disabled. The ramp in `_theme-tokens.scss` is now an orchid scale with
`--ap-accent-500: #8B42B8` — the boards' own fill, 5.88:1 with white, above AA — and
explicit roles: 300 tint only, 400 accent text (9.14:1, safe in either direction),
500 fill, 600 hover, 700 ink. Every alpha tint and glow was rebuilt from the same
base; a tint left on the old RGB shows the retired hue next to a new button. The
storefront and marketing palette are unchanged: this is the admin's accent.

**Navigation was drawn as a form button.** "Pricing & Rounds" and "Live Queue" in the
commissions toolbar used Payload's `buttonStyle="secondary"`, which is sized and
weighted for committing an edit, so two "go elsewhere" links competed with the page's
real actions. The boards draw them as small cards: white surface, hairline border,
large radius, bold ink label, accent glyph. That is now `AdminCardButton` +
`.ap-card-btn`, and it is the named primitive for toolbar navigation anywhere in the
admin. It renders a `Link`, not a `Button`, because not inheriting the button chrome
is the entire point.

The token contract test changed shape with this: it used to pin the hex, which would
have blocked any future palette work while proving nothing about legibility. It now
parses `--ap-accent-500`, computes WCAG contrast against white, and fails below 4.5:1.

### 9.C.ii One colour for icons (2026-12-05)

The admin carried four per-area hues — green for Content, pink for Design, blue for
Settings, gold for Shop — plus a fourth palette in the quick-action row, justified in a
token comment as "wayfinding only". Measured against the boards, that is not what they
do: every icon tile, count pill and hover border there is the single violet.

Wayfinding by colour only works once the reader has learned the mapping, and until then
four hues make a row of four shortcuts read as four unrelated features. All tiles now
resolve `--area-accent` / `--qa-accent` to `--ap-accent-500`, and the `--ap-area-*`
tokens are deleted rather than left unread — a palette nothing consumes is how the next
drift starts.

One exception, kept deliberately and asserted in the spec: the Discord tile holds its
brand mark. A third-party logo is an identity, not a category.

### 9.D Hard constraints inherited from the codebase

- **Mobile-first**: 44 px targets, one step per screen, stepper collapses to dots +
  `Step n of 3`, no horizontal overflow. The category summary row must be tappable as a
  whole row, not a 16 px chevron.
- **Density**: match `docs/admin-form-layout-and-density.md` — rows stack below 1024 px,
  custom fields inside a row declare `fieldWidthStyle`.
- **Tokens only**: `--theme-elevation-*`, `--ap-*`; no new colour vocabulary. The admin
  theme contract ratchet watches the stylesheet.
- **Motion**: 180 ms, one direction, `prefers-reduced-motion` respected — the existing
  `cs-tab-panel` rules are the precedent.
- **No new visual language.** Reuse `cs-card`, `cs-dashed-btn`, `cs-input-touch`,
  `studio-artist-btn`, and the `CategoryWizard` question-heading pattern.

---

## 10. Phases

**P0 — audit fixes (small, independent, ship first).** Replace the hardcoded hue literals
with `--ap-accent-*`; pin it with a spec that fails on any `hsl(241`, `#6366f1`,
`#8b5cf6` in the commission-settings tree. **Correction to the original claim:** the admin
accent is platform-brand, not per-studio — `_theme-tokens.scss` says one accent and no
colour outside that file. The defect was therefore a contract violation and a visible
mismatch (a periwinkle `#7472e3` against the plum `#b69acf`), not a theming feature gap.
The fix and the ratchet are the same either way. Six sites were affected, not four: the
ratchet found two more in `styles.ts` on its first run.

**P1 — list + routes (no behaviour change).** Landing list of types with summaries;
defaults and all-rounds rows; URL resolver with legacy redirects; the existing editors
mounted unchanged behind step 1 / `view=rounds` / `view=defaults`. Ships safely on its
own: the artist sees the new landing, and every old surface is still reachable. Includes
the radius ladder and the skeleton, because both are properties of the new container.

**P2 — wizard gating + save semantics.** Stepper, three steps, Save & continue,
focus/motion rules, completion panel. List cards gain their `Next:` action. Tour and
quick-action links move.

**P3 — per-type workflow.** Schema field, resolution helper, seeder change, step 2's
two-card choice, defaults panel ownership of the studio template, migration. This is the
only phase that touches stored data.

**P4 — polish.** Drag-to-reorder offerings (the array order is the order the request
form offers types in, so dragging is a real edit). The planned collapsible category
summaries were **dropped as unnecessary**: step 1 already shows one category at a time
through the existing pill rail, so there is no wall of tier tables left to collapse.
Wrapping the tier editor in another disclosure would have added a click without removing
scroll.

P0 is a bug fix. P1+P2 are reversible by reverting a component; P3 is reversible by
ignoring the new field (it defaults to inherit).

### 10.D One page gutter for the header and the content (2026-12-05)

Reported from a screenshot of the dashboard: the header's buttons did not line up with
the cards below, left or right.

Measured in the browser at 1728px, there were **three** numbers in play, not two:

- `.template-default__wrap` padded **2.45rem** on ordinary pages and **1.55rem** on
  canvas views (theme editor, page editor, commission settings);
- six custom containers — `.cs-container`, `.studio-artist-container`,
  `.payouts-container`, `.shop-settings-container`, `.integrations-container`,
  `.ap-list-view` — then applied `ap-page-gutter` **on top of** that frame, another
  1.85rem, which put commission-settings cards at 44.2px;
- the header's edge groups were inline-positioned at a hardcoded **20px**.

So on one viewport the header sat at 20, the dashboard's cards at 31.8 and commission
settings' at 44.2. The board draws them on one line (measured on
`photo_2026-12-05_14-26-02.jpg`: header ink at 49px, first card at 50px on a 1280
artboard).

The fix is one value, used everywhere: `--ap-gutter-desktop` / `--ap-gutter-mobile`
now feed the wrapper **and** the header's absolute offsets, `ap-page-gutter` no longer
adds horizontal padding (the frame already did), and the header's positioning moved
out of inline styles into `.custom-admin-header-left/right` — inline `left: '20px'` was
the reason the number was untraceable.

After: header, frame and card all resolve to **31.8px** at 1728 and **10.8px** at 390 on
the dashboard, area pages, commission settings (list, defaults, wizard), payouts,
collection lists and the theme editor's split view; no horizontal overflow at 1728,
1024, 768 or 390. The canvas views lose a little width (they had been double-padded
tighter, not wider) — the theme editor's preview pane still renders with its right edge
on the gutter.

Pinned by `tests/int/admin-theme-contract.int.spec.ts` (`puts the header and the content
frame on one gutter`, mutation-checked: restoring the 2.45rem literal fails it). jsdom
cannot measure alignment, so the browser pass is the real check.

**Not verified:** the header is only mounted on the platform host, so tenant-subdomain
admin screens were checked for content (they align) but not for a header — there is
none to align there.

### 10.C The phone pass, and what it found (2026-12-05)

The wizard had been measured but never touched. Clicking through it at 390px and 768px
on real studio data (`std_vronyakat`) turned up three things the desktop pass could not.

**Clicking an offering card goes to the round step, not the offer step.** That looked
like a bug until the card was read: it says "Next: plan a round", and the wizard resumes
at the first unfinished layer. The card's promise and the behaviour agree, so this is
left as designed.

**No horizontal overflow on any screen** — the one class of bug a narrow viewport is
most likely to expose, and the one worth checking first.

**Tap targets were not universal.** The earlier fix enumerated four screen classes
(`.cs-wizard, .cs-new-type, .cs-defaults, .cs-round-step`) and only floored
`.studio-artist-btn`. Measured, that left:

- the offerings list's own "New commission type" at 40.8px,
- "Add Task Step" at 40.8px (it is a `.cs-dashed-btn`, not a `.studio-artist-btn`),
- the mobile save button at 40.8px (`--ap-control-height` × this admin's 12px root),
- the rounds empty state's only call to action at **28.2px with 10.8px type** — it was
  Payload's `Button size="small"`, which `_admin-fields.scss` pins to 2.35rem with
  `!important`.

The enumerated form is the actual defect: a guarantee that has to be re-remembered at
every new screen is not a guarantee. It is now scoped to `.cs-container`, so any button
added later inherits it, and Payload's small size is floored where it is defined —
`_admin-fields.scss`, not the consumer — because `PlanRoundDrawer` portals into
`document.body` where a container-scoped rule cannot reach. The rounds banner's two
buttons moved off `Button size="small"` onto `studio-artist-btn`, so the rounds screen
and the wizard no longer run two button languages side by side.

Re-measured with the same script: every button on every commission-settings screen,
including the plan-round drawer, now computes at 44px or more at 390px. Pinned by
`tests/int/admin-theme-contract.int.spec.ts` (three source assertions; jsdom cannot
measure layout, so the browser pass above is the real check).

**One thing not fixed, because it is not this surface's:** on `?view=rounds` a platform
admin who is not a member of the studio being viewed gets seven transient
"Unauthorized: Authentication required" toasts, and every commission-settings view logs
a 403 on `GET /api/studios/:id`. `studioOwnerOrAdmin` correctly denies the REST read for
that account — the page works because the Local API path is used for the settings
themselves. Worth confirming against a real studio-owner login before changing any
access rule.

**Also seen and left alone:** the plan-round drawer's type chips render "YCH" and
"slot map" in different weights with no separator ("YCH slot map"), where the offerings
list shows a "SLOT MAP" pill. Cosmetic, and the chip row is a new component.

### 10.B Creating an offering asks how it is sold (2026-12-05)

Reported after the wizard shipped: creating a new commission type gave no way to choose
between open slots and a slot map.

The cause was not a regression from the redesign — the old type selector never had a
picker either; `addCustomType` took only a name — but the redesign made "New commission
type" the primary path, so the gap became the first thing an artist hits. §4 of this
document also asserted the slot style "is set at creation", which was never built.

Now `?view=new` renders `NewCommissionTypePanel`: name, then the two ways to sell, each
with its consequence spelled out, and one line saying the choice cannot change later
(rounds bind to the type; a seat map is inventory a customer may already have booked).
The created type carries `slotMode` explicitly instead of relying on the accidental
default, and the wizard header names it (`Slot map · sold per slot`).

Pinned by `tests/int/new-commission-type.int.spec.ts` (both choices reach `onCreate`,
radio semantics, unnamed submissions refused) and the route spec's round-trip of
`view=new`.

### 10.A Implementation status (2026-12-05)

Shipped: `8c2aa282`-era P0 plus the redesign and the workflow layer. Specifically:

- Landing list with a resolved summary per card (`offering-summary.ts`), a skeleton, and
  a drag handle outside the card button.
- URL state (`settings-route.ts`) with every legacy `?tab=` mapping, round-tripped by a
  spec; `useTabFromQuery` and the tab CSS deleted.
- Three steps with a stepper that refuses to skip an incomplete layer; the offer step is
  the old editor minus its switcher bar, so tiers, artwork and drag order are unchanged.
- Workflow layer: `workflow.useStudioDefault` on each type, schema + migration
  `20261205_150000`, defaults true so no existing studio changes behaviour, and the queue
  seeder resolving type → studio → built-in.
- Studio defaults panel owning capacity and the studio workflow; All rounds a destination.
- The empty state reuses `CommissionTypesGuideCard` as the explanation, with its action
  row removed because it duplicated the starter cards directly below it.

Deliberately not built: a completion panel. Step 3's success returns to the list, where
the card now says `· live` and the round is one click away; a second screen saying the
same thing was ceremony.

Open items for a later pass: the wizard's round step writes a round but does not offer
seat-map setup inline (the rounds panel still owns it), and offerings created from the
empty state are unsaved until Save, so a reload before saving loses them (unchanged from
before, but now visible in the URL).

### 10.E Opened-type chrome on a phone (2026-12-08)

Three fixes from using the wizard on a phone, all in the same surface:

- **The wizard head no longer offers Remove.** Removing a type is refused whenever an
  active or planned round references it (`evaluateCommissionTypeRemoval`), which is the
  normal state of a type an artist is working on — so a button in the opened type could
  only ever raise a toast. Removal stays on the offerings list, where the row states the
  blocking round before the artist commits to it. `WizardRemoveTypeButton`,
  `WizardRemoveTypeConfirm` and their confirm state are gone; `useRemoveCommissionType`
  is list-only and no longer takes confirm state.
- **The type name no longer collides with the categories count.** `.cs-type-header`
  shares one row between the label+input field and the `N categories` meta. Payload's
  base sheet gives inputs `width: 100%`; as a flex child that was a *base* width, and
  without `min-width: 0` the input refused to shrink below the browser's intrinsic input
  width and painted under the meta. The field's input is now shrinkable, and below 769px
  the meta drops to its own line (`flex-direction: column`) so the two can never share a
  line at any width.
- **The branded header scrolls away on phones.** It is the only top chrome on mobile and
  costs ~65px; a scroll listener in `CustomAdminHeader` adds `.is-scroll-hidden` below
  769px after a downward scroll and clears it at the top or on an upward scroll. The
  hide is a `translateY(-100%)` transition (compositor-only, no reflow; the sticky bar is
  out of flow while stuck, so no gap is left behind) and is disabled under
  `prefers-reduced-motion`. Desktop is unchanged. See the IA doc's header note.

---

## 11. Tests

- **Pure resolver** for a card's summary + `next` action: priced/unpriced, seat vs open,
  inherited vs custom, no round / upcoming / live. This is where the list's correctness
  lives, and it is cheap to pin.
- **Pure resolver** for the workflow source (type → studio → built-in) and for the
  legacy-URL mapping.
- **Component**: stepper gating (future steps inert, completed steps jump back), Save &
  continue advancing only after a successful save, focus landing on the question.
- **DB**: queue item created for a custom-workflow commission is seeded from the type,
  not the studio; inherited type still follows studio edits.
- **Regression**: the 28 commission specs, `tour-anchors`, `commission-settings-tabs`
  (rewritten for the resolver), `commission-settings-mobile` (stepper behaviour).
- **Audit pins**: no hue literals in the commission-settings tree (P0); the radius ladder
  is applied by role (P1); the loading state renders a skeleton, not a spinner (P1).

---

## 12. Risks

- **Step 1 is still a big screen.** Collapsing categories helps, but it wraps the tier
  editor and the drag sensors — do it last, behind its own spec.
- **Two save paths look alike.** Mitigated by "header Save never advances" and by
  hiding the mobile dock in the wizard; the rule must be copy, not just behaviour.
- **A round created against a half-understood type.** Step 3 shows the binding and the
  existing rounds first, so a duplicate campaign is a choice, never an accident.
- **Per-type workflow silently changes seeding.** The migration default (`inherit`) keeps
  today's behaviour byte-for-byte; the DB test is the guard.
- **Tour breakage.** Anchors are asserted by `tour-anchors.int.spec.ts`; keep the names,
  move the hosts, update the three routes in one change.

---

## 13. Acceptance

- The commission settings landing is a list of offerings; no tab bar anywhere.
- Creating an offering is: type → workflow choice → round, and finishes with either a
  live round or a one-click "Next: plan a round".
- An artist can reach every layer of an existing offering in two clicks from the list.
- Studio-wide settings (slot defaults, default workflow, AI rules) have a named home.
- Old `?tab=` links resolve; the tour still points at live anchors.
- The queue seeds its checklist from the offering that was sold.

---

## 14. Open decisions

1. **Open it now** as step 3's primary, with **Plan** secondary — or the reverse?
   Recommendation: open. The artist just finished setup; a planned round they must
   remember to open is the more common dead end.
2. **Completion panel**: keep it (share the form right away), or return straight to the
   list with a toast?
3. **Offering list order**: stored array order (recommended, P1) or drag-to-reorder
   from the start?
4. ~~**Defaults row**~~ — one panel for capacity and the studio workflow. AI rules stayed
   with the offering they describe, which is where the estimator reads them.
5. ~~**Seat-map (YCH) type skips step 1's price section**~~ — shipped: the step says the
   slots live on the round and the card's next action goes straight to the round.

---

## Appendix A — Design inputs and what was rejected

Three design skills were consulted. What each contributed, and what it did not:

**`redesign-existing-projects` (primary).** Its audit-first protocol produced §9.A: the
hue literals, the identical-radius nesting, the wall of tier tables, the spinner. Its
fix-priority order (tokens and colour first, then spacing and layout, then states, then
polish) is the ordering of §10. Its “work with the existing stack, do not migrate” rule
is why the plan reuses `cs-*` primitives rather than introducing a component library.

**`design-taste-frontend` (partial).** It declares multi-step wizards and admin panels
out of scope in its §13, and this is both. Taken from it anyway: the anti-tell list (no
AI-purple, no three-equal-card rows, no generic card look, no exclamation marks, no
“Oops”), the copy self-audit, and the requirement to declare a design read and dial
values before designing. Rejected: its landing-page mandates (hero viewport rules,
eyebrow caps, section families, image strategy) do not apply to a settings console.

**`high-end-visual-design` (selective).** Its craft rules informed the radius ladder,
the “cards earn their place” rule and the “motion must be motivated” discipline.
Rejected deliberately: `py-24`-scale section padding, display-font swaps, entrance
choreography and scroll reveals. Those are correct for an agency landing page and wrong
for a Payload admin an artist opens weekly. Adopting them would fight the admin chrome
and the theme contract ratchet, which is exactly the kind of unrequested restyling the
redesign skill warns against.

**One conflict resolved by judgement.** The anti-slop skill bans eyebrow labels and the
agency skill mandates them. Neither applies cleanly: the admin already has a label
convention (`cs-subtitle`, field labels, `ap-font-label`), and the plan uses that rather
than inventing a third voice.
