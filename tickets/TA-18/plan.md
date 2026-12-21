# Plan: TA-18 Snowfall background across the website

We add one decorative snowfall layer to the Trailmates website in `travel-test-app/web/`. It is a single full-screen canvas, mounted once in the root layout so that every page has it. It sits behind all content, takes no clicks, and gets a little faster and thicker as the visitor scrolls down. It pauses when the tab is hidden and stays still when the device asks for reduced motion.

> **Blocked on TA-6.** The checkout of `travel-test-app` has only a README: no `web/` folder, router, layout, colours or tests (see `research.md`). The file names below are what TA-6 is expected to provide, marked *(assumed)*. Rename them to match TA-6 once it lands.

## Changes

### travel-test-app

New files, in a `web/src/components/snowfall/` folder (follow TA-6's component folder name if it differs):

- `snowEngine.ts`: pure TypeScript, no React and no DOM.
  - `createFlakes(count, width, height, random)` builds a fixed pool of flakes. Each flake has x, y, radius, fall speed, drift phase and opacity. There are three size bands:
    - small (radius 1–1.5 px, slow)
    - medium (2–2.5 px)
    - large (3–4 px, fastest)
  - Fall speed grows with radius, so larger flakes look nearer.
  - `stepFlakes(flakes, dtMs, intensity, width, height)` moves each flake down by speed × dt × (1 + 0.5 × intensity). It adds a small sideways sine drift and wraps flakes that leave the screen back to the top at a random x.
  - `activeCount(poolSize, intensity)` returns how many flakes of the pool are drawn. That is 60% of the pool at intensity 0 and 100% at intensity 1. "Thicker" means more of the pool is drawn, with no new allocation.
  - `flakeBudget(width, height)` gives the pool size: about one flake per 9,000 px² of viewport, capped at 60 below 640 px wide and 160 otherwise. These numbers are starting points; tune them on real devices.
  - `scrollIntensity(scrollY, scrollHeight, viewportHeight)` returns 0–1: how far down the page the visitor is. It returns 0 when the page can't scroll.
- `Snowfall.tsx`: the React component.
  - Renders `<canvas className="snowfall" aria-hidden="true">`.
  - In one `useEffect` it:
    - gets the 2D context and sizes the canvas to the viewport × `min(devicePixelRatio, 2)`;
    - builds the pool;
    - runs a `requestAnimationFrame` loop that calls `stepFlakes` and draws soft white circles.
  - The intensity it uses moves towards the scroll target by about 5% per frame, so changes feel gentle.
  - Listeners:
    - `scroll`, passive: stores only the target intensity;
    - `resize`, debounced: resizes the canvas and rebuilds the pool;
    - `visibilitychange`: cancels the frame when hidden and restarts it when shown, resetting the frame clock so flakes don't jump;
    - the `(prefers-reduced-motion: reduce)` media query `change`: switches between the moving and still modes.
  - In reduced motion it draws about 20 still flakes once and starts no loop.
  - The canvas fades in with a CSS opacity transition over about 600 ms.
  - The effect's cleanup removes every listener and cancels the frame.
- `snowfall.css` (or the styling approach TA-6 uses):
  - `position: fixed; inset: 0; width: 100vw; height: 100vh; pointer-events: none; z-index: 0;`
  - opacity starts at 0, with `.snowfall--ready` setting it to 1;
  - `@media (prefers-reduced-motion: reduce)` turns the transition off.
- `snowEngine.test.ts` and `Snowfall.test.tsx`: see Tests.

Changed files:

- `web/src/App.tsx` or the root layout component *(assumed)*: render `<Snowfall />` once, before the router outlet, so it survives navigation. The not-found ("Lost in the snow") route must render inside this layout. Check this.
- The global stylesheet *(assumed, from TA-6)*:
  - Keep the night-blue background on `body`/`html`. The canvas is transparent, so the colour shows through.
  - Give the main content wrapper `position: relative; z-index: 1`, so headers, text, cards and buttons stack above the canvas.
- `web/src/test/setup.ts` *(assumed)*: add mocks for `matchMedia`, `HTMLCanvasElement.prototype.getContext` and `requestAnimationFrame`/`cancelAnimationFrame`, if TA-6 doesn't already have them. Use simple handwritten stubs; `vitest-canvas-mock` is an option if the team prefers it.

### travel-test-kb

- No product docs exist yet. After the ticket is built, add a short note on the snowfall layer to the KB: where it is mounted, the z-index rule for content, and reduced motion.

## Data

None. No API, storage or messages.

## Steps

1. Confirm TA-6 is merged and adjust the file names in this plan to match it.
2. Add `snowEngine.ts` with its unit tests. These are pure maths and can be reviewed alone.
3. Add `Snowfall.tsx` and `snowfall.css` with the moving loop and resize handling. Mount it in the root layout and add the content stacking rule.
4. Add scroll intensity and its smoothing.
5. Add the pause when the tab is hidden, and the reduced-motion mode, each with its component test.
6. Check by hand on a laptop and a phone:
   - frame rate in DevTools;
   - contrast of text over the background;
   - no layout shift (Lighthouse CLS stays at TA-6's value).
   Then run `npm run build` with no warnings and tune the flake budget.

## Tests

| Acceptance criterion | Proof |
|---|---|
| Snow behind every page | Component test: the layout renders the `.snowfall` canvas once. Manual or e2e check (if TA-6 has Playwright): visit Home, Trips, a trip, Enquire and an unknown URL ("Lost in the snow"); the canvas is present on each, and is not remounted when navigating. |
| Never blocks text, links, buttons, fields | Test: the canvas has `pointer-events: none` and `aria-hidden="true"`. Manual or e2e: click a link and type in an Enquire field while snow is running. |
| Faster and thicker on scroll down, calmer on scroll up | `snowEngine.test.ts`: `scrollIntensity` is 0 at the top and 1 at the bottom, and 0 for a page that can't scroll; `activeCount` and the step distance grow with intensity. |
| Sizes, larger faster, sideways drift | `snowEngine.test.ts` with a seeded random: the pool has three size bands; mean speed rises with radius; x changes across steps while staying within bounds. |
| About 60 fps; fewer flakes on small screens | `flakeBudget` test: 375×667 gives at most 60; 1440×900 gives at most 160. Manual check in DevTools on a laptop and a mid-range phone. |
| Pauses when hidden | `Snowfall.test.tsx`: set `document.visibilityState` to "hidden" and dispatch `visibilitychange`; `cancelAnimationFrame` is called and no new frame is requested. Set it back to "visible"; a frame is requested again. |
| Reduce motion: no snow moves | `Snowfall.test.tsx`: with `matchMedia` returning matches for reduced motion, `requestAnimationFrame` is never called. Flipping the query at runtime stops a running loop. |
| WCAG AA contrast, no jump | Manual contrast check of text on the night-blue background with the snow running. The canvas is fixed, so it is out of flow; the fade-in uses opacity only. |
| `npm run build` clean, tests | CI runs `npm run build` and the test command. |

Existing tests: whatever TA-6 adds must keep passing. None exist on this checkout.

## Risks and open points

- **TA-6 missing** (blocking). All paths are assumed. Settle by merging TA-6, or by pointing to the branch where it lives.
- **What scroll means.** I assumed position on the page: further down means more snow, and going back up calms it. The other reading is scroll speed: snow picks up while scrolling and then settles. Asked the reporter. With speed, only `scrollIntensity` changes, plus a decay.
- **Contrast of light text directly on the background.** Flakes passing behind white text lower its contrast for a moment. Mitigations, from lightest to strongest: keep flake opacity at 0.8 or less and the radius small; give text blocks that sit directly on the background a subtle shadow or a translucent panel. Asked the designer.
- **Reduced motion: still flakes or none.** I chose about 20 still flakes, so the winter look stays. The ticket allows either.
- **Low-end phones.** The flake numbers are guesses until measured. If frames drop, lower the budget further or skip drawing the smallest band on small screens.
