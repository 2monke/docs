# Live-preview split: three scrollers, and why only two remain

**Reported 2026-12-05.** With the page editor open on the right and the preview on the
right, hovering a component in block B scrolled the field pane up to its field, which
scrolled the whole page, which moved the preview pane, which put a *different* component
under the pointer — which fired another hover. Up, down, up, down, until the artist moved
the mouse away.

## What was actually wrong

Measured at 1728×1000 on `Vronyakat Home` (4 blocks):

```
preview pane   top 253  height 874  →  bottom 1127, in a 1000px viewport
field pane     top 253  height 1297 (its content height — not a scroller)
document       scrollHeight 1566
```

Three things were stacked:

1. **The preview was too tall for its space.** Its height came from
   `100vh - --branded-header-height - --doc-controls-height` = `1000 - 70.2 - 55.9` = 874.
   That math ignores the breadcrumb row, so the pane started at 253, not 126. It could
   never stay pinned: scrolling the document 300px moved the pane up 127px.
2. **The field pane was not a scroller.** `.collection-edit__main` had `overflow-y: auto`
   but a height equal to its content, so the document scrolled instead.
3. **The hover reveal called `element.scrollIntoView()`**, which walks every scrollable
   ancestor — including the document. So the very act of revealing a field moved the
   canvas.

The loop is structural: hover → reveal → document scroll → preview moves → new hover.

## The fix: the split is an app shell

```
.collection-edit__main-wrapper   height: var(--lp-split-height);  overflow: hidden
├── .collection-edit__main       height: 100%;  overflow-y: auto   ← fields scroll here
└── .live-preview-window         height: 100%;  position: relative ← iframe scrolls itself
```

and the document is exactly one viewport tall, so it cannot scroll at all.

`--lp-split-height` is **measured**, not computed: `LivePreviewSplitter` takes the shell's
position in document coordinates (`rect.top + scrollY`), subtracts the wrap's bottom
padding and any excess from `.template-default`'s own `min-height`, and publishes the
result. The `calc()` in CSS is only the first-paint fallback.

The reveal now goes through `scrollToElementWithinPane` (`src/lib/theme/preview-scroll.ts`),
the admin-side mirror of `scrollToElementWithinPreview`. Both directions scroll exactly one
surface:

- field hovered in the admin → the **preview** scrolls to the element;
- element hovered in the preview → the **field pane** scrolls to the field.

## Two cascade traps (both cost an hour)

**Layers reverse for `!important`.** `.template-default { min-height: … !important }` lives
inside `@layer payload`; the split-view block does not. An *unlayered* `!important` loses to
a layered one, so the override written next to the split silently did nothing. The
exceptions now live inside the layer, beside the rules they relax.

**`position: sticky` is not a pin when the box is taller than the space.** The preview was
sticky the whole time. It still slid, because a sticky element taller than its viewport
remainder has nowhere to stick. Making it viewport-bound (`height: 100%` of a measured
shell) is what actually holds it still.

## Verification

Browser, real page, four blocks, 1728×1000:

```
wheel over form      pane 0 → 259    document 0    preview 288
wheel over preview   pane 259        document 0    preview iframe 0 → 420
window.scrollTo(500) pane 259        document 0    preview 288
hover off-screen fld pane 0 → 246    document 0    preview 288
```

Long-sample trace (25 samples, 120ms apart) reports one distinct scroll position for the
document and the preview. The theme editor shares the layout and measures identically.

Pinned by `tests/int/field-pane-scroll.int.spec.ts` (7 assertions, mutation-checked: making
the helper always fall back to `scrollIntoView` fails three of them) and two source
assertions in `tests/int/live-preview-splitter.int.spec.ts`.

## Not verified

- Safari and Firefox. `overscroll-behavior` and `:has()` are both supported, but the
  scroll-lock behaviour under rubber-banding was not exercised.
- Below 1280px the inline preview does not open at all in this environment (1200 and 1100
  were checked); that is pre-existing and untouched.
- Popped-out preview (a separate browser window) is a different document and was not
  re-tested; it never had two scrollers.
