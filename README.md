# Mobile VDP prototype: controlled sheet vs. native document scroll

Two takes on the same mobile vehicle detail page (VDP). Both have a persistent header, a scrollable photo gallery, a content bottom sheet with three snap positions (collapsed, peek, full), and a CTA tray that hides when the inline CTA block is on screen.

| File | Approach | Status |
|---|---|---|
| `vdp-mvt.html` | **Controlled sheet.** The page never scrolls; inner containers scroll and JS moves the sheet. | Current. Recommended. |
| `vdp-mvt-docscroll.html` | **Native document scroll.** The sheet is in normal page flow and the browser scrolls it. | Experiment (frozen at an earlier UI snapshot—predates `.edge-fade`, the `.sheet-intro`/`.mini-title` frosted bar, gallery fade at `full`, and Vehicle Details accordion). Untested on device when written; felt less controlled in testing. |

Related references: `vdp-mvt-gemini.html` and `gemini.md` (the alternative that informed the fixed header/tray and bottom-tint fix), and `VDP-Phone.html` (an earlier prototype that uses native document scroll).

## React Aria reference

The project started from the React Aria Sheet component as a reference: https://react-aria.adobe.com/Sheet

- **Nothing from React Aria is used in the code.** There is no package, no import and no copied source. The sheet is plain HTML, CSS and JS.
- **Why not:** this prototype needs a non-modal bottom sheet with three snap positions over a still-scrollable gallery. It also needs to stay plain HTML/CSS/JS. I didn't confirm whether React Aria's Sheet supports that, so treat the "why not" as a design decision, not a verified comparison.
- **What was used instead:** the WAI-ARIA Authoring Practices (APG) patterns, applied by hand:
  - `<section aria-label="Vehicle details">` on the sheet (implicit `region` landmark; `.gallery` uses an explicit `role="region"`).
  - A grabber `<button>` with `aria-expanded` and `aria-controls`.
  - Arrow Up/Down, Enter, Space and Escape on the grabber.
  - A polite live region that announces "Details collapsed / partly open / fully open".
  - `inert` on the CTA tray while it's hidden.
  - `prefers-reduced-motion` support.

## Approach 1: controlled sheet (`vdp-mvt.html`)

- `html`, `body` and `.app` are locked (`overflow: hidden`, `100dvh`). The document itself never scrolls.
- The gallery and the sheet content are separate inner scrollers.
- The sheet is positioned with `transform: translate3d(0, var(--sheet-y), 0)`. JS drives it with Pointer Events:
  - Velocity projection (about 180ms of momentum) picks the snap on release.
  - Rubber-banding at 25% past the ends.
  - A touch pull-down collapses the sheet from full when the content is scrolled to the top.
  - The snap animation is `transform 400ms cubic-bezier(.2, .7, .2, 1)`.
- Snap heights are computed from the layout in `measure()` (price card bottom for peek, `#sheetIntro` bottom for collapsed), so they follow content changes.
- Keyboard and ARIA: the grabber is a button with `aria-expanded` and `aria-controls`, supports Arrow Up/Down, Enter, Space and Escape, and announces changes through a live region.

**Pros**
- Predictable. The sheet follows the finger, snaps by intent (velocity), and animates with a fixed curve on every device.
- Snap positions are exact and don't depend on browser scroll physics.
- Works the same in desktop device mode and on iOS.

**Cons**
- **Safari's toolbar never collapses.** iOS Safari only minimizes its bar when the document scrolls, and nested scroll containers don't count. The toolbar stays at its large initial size.
- More JS to maintain (drag, momentum, pull-down).
- Needs the Safari 26 bottom-tint workarounds below.

### Safari 26 bottom toolbar tint

Safari 26 colors its bottom bar from the topmost, opaque, full-width `position: fixed` element at that edge. The fix in this file:
- `.tray` and `.app-header` are `position: fixed`.
- A 12px fixed `.edge-bottom` strip (`--fog`) keeps the tint when the tray slides away. Safari appears to need roughly 10px or more of thickness (from `gemini.md`; not independently verified).
- `.edge-fade` softens the content edge above that strip.
- `html, body` background is `#000049`, with `theme-color` `#000049` and `apple-mobile-web-app-status-bar-style: black-translucent` for the status bar.

## Approach 2: native document scroll (`vdp-mvt-docscroll.html`)

- The document scrolls. The gallery is `position: fixed` behind the sheet. A transparent `.sheet-spacer` pushes the sheet down so the gallery stays touchable above it.
- The sheet is in flow with a sticky head. Swiping the sheet scrolls the page, so Safari can collapse its toolbar.
- Snap targets are `window.scrollY` values (collapsed = 0). When scrolling stops between targets, JS glides to the nearest one using smooth `scrollTo`.
- Sizes use `100svh` through a hidden probe so layout stays stable while the toolbar collapses. Fixed layers use a `--col` inset to keep a 430px column on wide screens.

**Pros**
- Safari's toolbar collapses on scroll, like a normal page.
- Less gesture code. The browser handles touch tracking and momentum.

**Cons: native scroll is less predictable**
- Momentum flings can overshoot or skip a snap point. The browser owns the physics, and they differ by device and iOS version.
- My snapping only runs after scrolling stops (140ms debounce), so it reads as a late correction, not a decision made at release.
- No velocity projection or rubber-banding.
- The toolbar collapsing changes the viewport height mid-gesture, which can cause jitter in fixed layers and the bottom tint.
- The page loads already scrolled to the peek position (`scrollRestoration = 'manual'`), so check load behavior carefully.
- Mouse drag on desktop doesn't move the sheet (wheel and touch do).
- Snap motion uses the browser's smooth scroll, not the 400ms curve.

### Known iOS Safari document-scroll issues the controlled approach avoids

These are general iOS Safari behaviors with document scrolling. They were not reproduced or measured in these files; they're the reasons a locked document is the safer default.

1. **Viewport resizes while the toolbar collapses.** Safari's toolbar shrinks and grows during a scroll, so the visible viewport height changes mid-gesture. Fixed layers (header, tray, `.edge-bottom`) and anything sized in `vh`/`dvh` can jump or jitter, and `100vh` doesn't match the visible area. A locked document never triggers the toolbar, so the viewport stays stable.
2. **Scroll chaining to the page.** When an inner scroller reaches its end, iOS can pass the scroll to the page behind it, so the page moves under overlays and sheets. In `vdp-mvt.html`, `html`/`body` are locked and the gallery and sheet use `overscroll-behavior: contain`, so there is nothing behind to scroll.
3. **Page rubber-band bounce.** Document scroll overscrolls past the top and bottom, revealing the background and dragging fixed layers with it. `overflow: hidden` plus `overscroll-behavior: none` on `html`/`body` prevents it.
4. **Unreliable snapping during momentum.** Native scroll snapping and `scrollTo({ behavior: 'smooth' })` can overshoot, skip snap points, or fight a user's fling. This is the less-controlled feel seen in `vdp-mvt-docscroll.html`. The controlled sheet picks a snap from release velocity and animates with its own curve.
5. **Sticky/fixed jitter during momentum.** Sticky headers and fixed layers can shake by a pixel or two while the page coasts, especially while the toolbar animates. In `vdp-mvt.html` the sheet head is sticky inside its own scroller, not on the page.

**Not avoided by either approach:** the Safari 26 bottom toolbar tint issue (see "Safari 26 bottom toolbar tint" above). It still needs the fixed tray, the `.edge-bottom` strip and the `#000049` backgrounds.

## Recommendation

Use `vdp-mvt.html` for the prototype. A controlled, repeatable sheet matters more for design review than a collapsing toolbar. Revisit `vdp-mvt-docscroll.html` only if the toolbar behavior becomes a requirement. If so, the next thing to try is CSS scroll snap (`scroll-snap-type: y proximity`, or a snap layout that doesn’t trap scrolling below `full`—avoid `y mandatory` with only those three stops, since releasing a scroll further down the page would snap back up to `full`).

## Running it

Serve the folder over HTTP (for example `python3 -m http.server 8000`) and open `http://localhost:8000/vdp-mvt.html`. Test on a phone in a private tab for a clean Safari tint on first load. The published version is at `https://childreth-cg.github.io/vdp-update/vdp-mvt.html`.

## Not yet verified

Layout and behavior in these files have not been checked in a real browser by the author of this README. In particular, the squircle `corner-shape` (currently `round`), the Safari tint threshold, and the docscroll variant's snap behavior on device are unconfirmed.
