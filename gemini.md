# iOS Safari 26 Bottom Toolbar Tint Fix — Reasoning for `vdp-mvt-gemini.html`

## Symptom
On iOS Safari 26 (Liquid Glass floating bottom toolbar), loading `vdp-mvt.html` paints the bottom browser toolbar area dark navy (`#000049`), then refreshing flips that area to the intended light fog (`#f4f6f9`).

Pixel comparison of both states (`924×2000` screenshots) confirms that **100% of the rendered page layout above `y = 1766` (header, gallery, sheet, price card, CTA tray, buttons) is pixel-identical** between initial load and refresh. Only the bottom ~100 CSS px below `.app` (`height: 100dvh`) changes—which is **Safari’s native `WKColorExtensionView`**, not rendered DOM.

---

## Root Cause (WebKit `fixedContainerEdges` / `PageColorSampler`)
In iOS Safari 26, `<meta name="theme-color">` is ignored for bottom toolbar tinting. Instead, WebKit’s `LocalFrameView::fixedContainerEdges` / `PageColorSampler` dynamically determines top and bottom chrome extension colors per edge:

1. **Edge hit-test:** WebKit hit-tests ~4px inward from the viewport edge (top and bottom independently) and walks up the ancestor chain looking for a `position: fixed` or `position: sticky` container.
2. **Qualification rules:** The fixed container must be topmost/un-occluded at that edge, span >90% of the viewport width, exceed minimum thickness (~10px), and declare an opaque CSS `background-color`.
3. **Fallback:** If no qualifying fixed container is found at an edge, WebKit falls back to the `<body>` / `<html>` background color.

### Why `vdp-mvt.html` failed on cold load and flipped on refresh
1. **`.edge-bottom` was occluded and ignored by hit-testing:**
   - Original: `.edge-bottom { position: fixed; bottom: 0; height: 24px; background: var(--fog); z-index: 0; pointer-events: none; }`
   - `.app` sat directly on top of it at `z-index: 1`.
   - Hit-testing the bottom edge landed on `.tray` inside `.app`, never `.edge-bottom`.
2. **`.tray` was `position: absolute`, not `position: fixed`:**
   - Walking up `.tray` → `.stage` (`overflow: hidden`) → `.app` → `body` found **no `position: fixed` ancestor**, so WebKit fell back to `html, body { background: var(--midnight); }` (`#000049`).
3. **Cold load vs. refresh race:**
   - On cold load, WebKit’s initial sampling pass runs while fonts (`document.fonts.ready`), images, `.sheet`’s initial `translate3d(0, 100%, 0)` → `peek` snap, and `100dvh` toolbar geometry are still settling, locking onto `#000049`. On reload, cached assets and Safari’s settled toolbar state trigger a re-sample where the shim occasionally registers.

---

## Key Design Constraint: Keep the Top Status Bar / Dynamic Island `#000049`
An intuitive shortcut—changing `html, body` to `background: var(--fog)`—was **intentionally rejected**.

If `html, body` is light (`#f4f6f9`), any moment where Safari falls back to the root background at the top edge (initial frame, older iOS Safari 15–18, or in-app WebViews that don’t run `fixedContainerEdges`) produces a **white status bar behind the clock and Dynamic Island** above the navy header.

Keeping `html, body { background: var(--midnight); }` guarantees `#000049` behind the status bar everywhere.

---

## Changes Made in `vdp-mvt-gemini.html`

| Area | Original (`vdp-mvt.html`) | Updated (`vdp-mvt-gemini.html`) | Why |
|---|---|---|---|
| `html, body` | `background: var(--midnight)` | **Kept `#000049`** | Prevents white status bar fallback on all iOS versions, cold loads, and in-app WebViews. |
| `.app` | `z-index: 1; padding-top: env(safe-area-inset-top)` | Removed `z-index: 1`; `padding-top: calc(var(--header-h) + env(safe-area-inset-top, 0px))` | Avoids creating an outer stacking context and reserves exact space for the fixed mobile header. |
| `.app-header` | `position: relative` flex item, transparent bg | `position: fixed; top: 0; left: 0; right: 0; z-index: 5; background: var(--midnight);` with `safe-area-inset-top` padding (reverted to flex item in desktop `@media`) | Explicitly satisfies Safari 26’s top edge sampler with `#000049` in addition to `html/body` and `theme-color`. |
| `.tray` | `position: absolute; bottom: -28px; height: 92px + safe-area` | `position: fixed; left: 0; right: 0; bottom: 0; z-index: 6; min-height: 66px + safe-area` with `max()` safe-area padding (reverted to `position: absolute` in desktop `@media`) | Makes the visible CTA bar itself a real, topmost, un-occluded, full-width, ~66px-tall `position: fixed` bottom container so Safari 26 samples `--fog` on first paint without needing `--tray-tuck`. |
| `.edge-bottom` | Outside `.app` at `z-index: 0` with `pointer-events: none` | Moved inside `.stage` right before `.tray` at `z-index: 3`, `height: 12px`, **no `pointer-events: none`** (`display: none` on desktop) | Invisible under `.tray` (`z-index: 6`) on load; when `.tray.is-hidden` translates off-screen during full-sheet scroll over the `--fog` sheet, this `12px` (>10px threshold) topmost fixed strip keeps Safari’s bottom bar `--fog` instead of snapping back to `#000049`. |
| `.sheet-scroll` | `padding-bottom` only | Added `scroll-padding-bottom` matching fixed tray height | Prevents keyboard-focused elements from scrolling behind the fixed `.tray` (WCAG 2.4.11). |
| `measure()` JS | `tray.offsetHeight - cssPx('--tray-tuck')` | `tray.offsetHeight` | Removed `--tray-tuck` hack since `.tray` now sits flush at `bottom: 0` with ~66px visible height (matching the original `92 - 28 = 64px`). |

---

## Verification Checklist for Testing on Device
1. **Cold load in a brand-new Safari 26 tab (not refresh):**
   - Top status bar / Dynamic Island is `#000049`.
   - Bottom area behind Safari’s Liquid Glass pill is `#f4f6f9` immediately on load.
2. **Refresh:**
   - Both top (`#000049`) and bottom (`#f4f6f9`) remain identical with no flash or shift.
3. **Expand sheet to `full` and scroll so inline CTAs hide `.tray`:**
   - Bottom Liquid Glass area stays `#f4f6f9` (held by `.edge-bottom` at `z-index: 3`) instead of flashing navy.
4. **Collapse sheet via gallery scroll (`collapsed` snap):**
   - `.tray` remains pinned at `bottom: 0`, bottom toolbar stays `#f4f6f9`.
5. **Desktop viewport (`>= 500×700`):**
   - `.app` stays a `430×932` centered phone frame, `.app-header` and `.tray` stay scoped inside the frame, and `.edge-bottom` is hidden.
