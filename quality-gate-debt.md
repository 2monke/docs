# Quality-gate debt on `feat/dasbhoard-enhancements`

`node scripts/quality-gates.mjs` is the ub-mode ratchet: new functions must meet
their tier limit, existing ones may not grow structurally (+1 CC), and a new
duplicate pair fails. The branch adds a large admin surface, so the gate reports
debt. This file records it so the debt is deliberate and visible rather than
refreshed into silence.

**State after the ub-mode pass (2026-12-05): 38 violations → 27, Tier A → 0.**

Tier A is money, auth, tenant and data code. It is clean: every function in that
tier meets its limit, and the four that were over now have behaviour tests.

## What the pass changed

| Function | CC before → after | Proof |
| --- | --- | --- |
| `authenticateLogin` (login) | 36 → 8 | 10 new behaviour tests |
| `enforceUniqueRoundName` | 15 → 9 | 18 existing assertions |
| `seedQueueChecklistFromTemplate` | 12 → 6 | 11 existing assertions |
| `loadWorkflowForCommission` | 11 → 2 | existing seeding spec |
| `resolveWorkflowTemplate` | 11 → 5 | existing seeding spec |
| `readTypes` (pricing scope) | 13 → 3 | — (Tier A, now under limit) |
| `buildCommissionPricingFragments` | 22 → 2 | 7 new behaviour tests |
| `resolvePricingSections` | 18 → 10 | 12 existing assertions |
| `canonicalizeCommissionSettingsRoute` | 11 → 8 | 26 existing assertions |
| `canPreviewHiddenStudioContent` | 11 → 5 | via the two cache callers |
| `CommissionSettingsAdminView` | 208 → 173 | parse/save extracted + tested |
| `getSettingsSnapshot` | 23 → 14 | 5 new behaviour tests |

The extraction that mattered most is `parseCommissionTypes` /
`buildCommissionSettingsPayload`: the stored document shape and the editor's
shape now convert in one tested place, in both directions, instead of inline in
one 208-CC component.

## What remains

All Tier B (UI). Their CC is mostly conditional JSX, so reducing it means
decomposing screens, not renaming branches.

- `CommissionSettingsAdminView` 173 — state, handlers and the whole wizard
  render. Next step: a `useCommissionSettingsEditor` hook owning load/save/dirty,
  and one component per view (list / offer / workflow / round) fed by it.
- `RoundStep` 169, `SeatManagerPanel` 143, `PlanRoundDrawer` 77 — the round
  planning flows. Each is one screen doing form + preview + validation.
- `CommissionRoundsPanel` 142 — same, for the rounds list and its actions.
- `GroupBreadcrumbManager` 107 — breadcrumb derivation from the route tree.
- `CustomAdminHeader` 69, `LivePreviewSplitter` 52, `AdminMobileSaveDock` 11 —
  header chrome; the splitter also owns the shell measurement.
- `PriceList` 36, `CommissionPricingScopeField` 34, `OfferStep` 28,
  `ChecklistTab` 11, `CommissionSettingsHeader` 9, `PricesContent` 10.
- `listenPreviewEvents` 34, `sendToPreviewSurfaces` 18, `setAdminActiveBlock` 7,
  `resolveLivePreviewContext` 32, `lookupStudio` 9 — the preview transport.
- `createRound` 23, `updateRound` 24, `generateMetadata` 20, and four cache
  getters that each grew by 2.

None of these is a correctness bug; they are shape debt. Two honest ways out:

1. **Refactor**, in the order above (biggest first), each landing with its spec.
2. **Re-baseline deliberately**: `node scripts/quality-gates.mjs --write-baseline`
   once the list above is accepted as known debt. Do it in its own commit so the
   decision is reviewable, and keep this file next to it.

Refreshing the baseline without this file is how the debt became invisible the
first time.
