# Plan: TA-18 Snowfall background across the website

We add one decorative snowfall layer to the Trailmates website in `travel-test-app/web/`. It is a single full-screen `<canvas>`, mounted once in `src/components/Layout.tsx`, so every page has it and it doesn't restart when the visitor navigates. It sits behind all content and takes no clicks. It gets a little faster and thicker as the visitor scrolls down the page. It pauses when the tab is hidden. With "reduce motion" on, no snow is shown.

> **Revised after the answers of 2026-12-21.**
> - The designer chose **variant B**: the page stays cream, and the flakes are faint grey-blue (`--color-night-soft` at low opacity), not white. Variant A (night-blue re-theme) is dropped. No colour role other than the new `--color-flake` changes.
> - Scroll means **how far down the page** (Q2, read as agreeing with the assumption).
> - With reduce motion on, **no snow** (Q4, read as "none"). The answer can also mean "don't build reduced-motion handling", which conflicts with two ticket criteria. Asked the reporter to confirm. The plan keeps the handling either way. Only the still-flake count could change.

## Changes

### travel-test-app (`web/`)

**New: `src/components/snowfall/`**

- `snowEngine.ts`: pure TypeScript, no React and no DOM.
  - `createFlakes(count, width, height, random)` builds a fixed pool of flakes. Each flake has x, y, radius, speed, drift phase and opacity. There are three size bands:
    - small: radius 1–1.5px, slowest, opacity about 0.15
    - medium: radius 2–2.5px, opacity about 0.25
    - large: radius 3–4px, fastest, opacity at most 0.35
  - Speed grows with radius, so larger flakes look nearer. Opacity stays low because grey-blue on cream shows much more than white on night-blue would.
  - `stepFlakes(flakes, dtMs, intensity, width, height)` moves each flake down by speed × dt × (1 + 0.5 × intensity). It adds a small sideways sine drift. A flake that leaves the bottom goes back to the top at a random x. `dtMs` is capped at about 50ms, so a long frame gap doesn't make flakes jump.
  - `activeCount(poolSize, intensity)` returns how many flakes of the pool are drawn: 60% at intensity 0, 100% at 1. "Thicker" means drawing more of the same pool, with nothing allocated while scrolling.
  - `flakeBudget(width)` gives the pool size: 60 below 640px wide (the site's breakpoint) and 150 otherwise. These numbers are starting points; tune them on real devices.
  - `scrollIntensity(scrollY, scrollHeight, viewportHeight)` returns 0–1, how far down the page the visitor is. It returns 0 when the page can't scroll.
  - `MAX_FLAKE_OPACITY = 0.35`, exported so a test can check the cap.
- `Snowfall.tsx` exports `Snowfall()`.
  - It renders `<canvas ref={…} className={styles.snowfall} aria-hidden="true" />`. No inline styles (`tokens.test.ts` forbids `style={{`).
  - In one `useEffect`:
    - Read `matchMedia('(prefers-reduced-motion: reduce)')`. If it matches, clear the canvas, keep it hidden (no `ready` class) and start no loop.
    - Get the 2D context. If it is null, do nothing. This is also the path jsdom takes without a stub.
    - Read the flake colour once with `getComputedStyle(canvas).color`. The CSS sets it from the token, so no raw colour is written in TypeScript.
    - Size the canvas to the viewport × `min(devicePixelRatio, 2)` and build the pool.
  - Moving mode: a `requestAnimationFrame` loop.
    - Each frame, the drawn intensity moves about 5% towards the target intensity, so changes are gentle, both going down and coming back up.
    - Then call `stepFlakes` and draw soft circles with `globalAlpha` set to each flake's opacity.
  - Listeners:
    - `scroll`, passive: computes only the target intensity;
    - `resize`, debounced about 150ms: resizes the canvas and rebuilds the pool;
    - `visibilitychange`: hidden cancels the frame; visible resets the frame clock and requests a frame again;
    - the reduced-motion query's `change`: turning it on cancels the loop, clears the canvas and removes `ready`; turning it off starts the loop.
  - After the first moving frame, add the `ready` class to start the fade-in. Use the ref and `classList`, not state, so the layout doesn't re-render.
  - Cleanup removes every listener and cancels the frame. It must be safe under StrictMode's double effect (`src/main.tsx`).
- `Snowfall.module.css`:
  - `.snowfall`:
    - `position: fixed; inset: 0; width: 100%; height: 100%;`
    - `pointer-events: none; z-index: -1;`
    - `color: var(--color-flake);`
    - `opacity: 0; transition: opacity 600ms ease;`
  - `.ready { opacity: 1; }`
  - The existing reduced-motion block in `global.css` already cuts the transition.
- `snowEngine.test.ts` and `Snowfall.test.tsx`: see Tests.

**Changed**

- `src/components/Layout.tsx`: render `<Snowfall />` as the first child of `div.shell`.
- `src/components/Layout.module.css`: add `position: relative; isolation: isolate;` to `.shell`.
  - This gives the shell its own stacking context. The canvas at `z-index: -1` then paints above the body's cream background but below all of the shell's content, with no z-index on any other element.
  - The skip link (`z-index: 10`) still sits on top.
- `src/styles/tokens.css`: add one role, `--color-flake: var(--color-night-soft);`, next to the other roles. No other token changes.
- `src/test/setup.ts`: add global stubs, so every test that renders `Layout` keeps working:
  - `window.matchMedia` returns `matches: false` with `addEventListener`/`removeEventListener`;
  - `HTMLCanvasElement.prototype.getContext` returns a small fake 2D context (`clearRect`, `beginPath`, `arc`, `fill`, `setTransform`, and settable `fillStyle`/`globalAlpha`).
  - Handwritten stubs, so there is no new dependency.

### travel-test-kb

- After the ticket is built, add a short note on the snowfall layer to the KB:
  - where it is mounted;
  - the stacking rule (`.shell` isolates, the snow is at -1);
  - the `--color-flake` token and why it is grey-blue (cream page, designer's choice B);
  - with reduce motion on there is no snow.

## Data

None. No API, storage or messages.

## Steps

1. `snowEngine.ts` and `snowEngine.test.ts`. Pure maths, reviewable alone.
2. Stubs in `src/test/setup.ts`. Run `npm test`: everything still passes.
3. `--color-flake` in `tokens.css`. `Snowfall.tsx` and `Snowfall.module.css` with the moving loop, resize and fade-in. Mount it in `Layout.tsx` and add the `.shell` stacking rule.
4. Scroll intensity and its smoothing.
5. The pause when hidden and the reduced-motion handling, each with its tests in `Snowfall.test.tsx`.
6. Check by hand on a laptop and a phone:
   - the flakes are visible but faint on cream, in the gaps between header, cards, form and footer; tune the opacities with the designer if needed;
   - frame rate in the DevTools performance panel;
   - contrast of page text (`h1`s, `.lead`, trip page text, Enquire intro, "Lost in the snow") with flakes passing behind;
   - Lighthouse CLS unchanged from TA-6.
   Then tune `flakeBudget`. Run `npm run lint`, `npm test` and `npm run build` with no warnings.

## Tests

| Acceptance criterion | Proof |
|---|---|
| Snow behind every page | `Snowfall.test.tsx`, using `renderRoute` like `router.test.tsx`: for `/`, `/trips`, `/trips/ladakh-stars`, `/enquire` and `/no-such-page`, exactly one `canvas.snowfall` is in the document. Navigating from Home to Trips with `userEvent` keeps the same canvas element (not remounted). |
| Never blocks text, links, buttons, fields | Test: the canvas has `aria-hidden="true"`; `Snowfall.module.css` contains `pointer-events: none` and `z-index: -1`, and `Layout.module.css` contains `isolation: isolate`. jsdom doesn't apply CSS, so read the files like `tokens.test.ts` does. The existing `router.test.tsx` and `EnquirePage.test.tsx` click links and type in fields with the snow mounted. Manual: click and type in a real browser while it snows. |
| Faster and thicker going down, calmer going up | `snowEngine.test.ts`: `scrollIntensity` is 0 at the top, 1 at the bottom, and 0 when the page can't scroll. `activeCount` grows with intensity. One `stepFlakes` moves a flake further at intensity 1 than at 0. |
| Sizes; larger faster; sideways drift | `snowEngine.test.ts` with a seeded random: all three bands are present; the mean speed of large > medium > small; x changes across steps; no flake's opacity is above `MAX_FLAKE_OPACITY`. |
| ~60 fps; fewer flakes on small screens | `flakeBudget(375) < flakeBudget(1440)`, and `flakeBudget(375) <= 60`. Manual frame-rate check on a laptop and a mid-range phone. |
| Pauses when hidden | `Snowfall.test.tsx` with `vi.spyOn(window, 'requestAnimationFrame')` and `cancelAnimationFrame`. Set `document.visibilityState` to "hidden" (with `Object.defineProperty`) and dispatch `visibilitychange`: `cancelAnimationFrame` is called and no new frame is requested. Back to "visible": a frame is requested again. |
| Reduce motion: no snow moves | `Snowfall.test.tsx`: with `matchMedia` returning `matches: true`, `requestAnimationFrame` is never called, `arc` is never called, and the canvas has no `ready` class. Firing the query's `change` with `matches: true` while moving cancels the loop and clears the canvas. |
| WCAG AA contrast; no jump | `tokens.test.ts` keeps passing (no raw colour). Manual contrast check of text on the page with flakes passing behind, on each page. A rough estimate gives about 7.8:1 for body text and 5.5:1 for muted text at the darkest flake pixel (see `research.md`). If a check fails, add a subtle text shadow or translucent panel (Q3 allows it). The canvas is fixed and the fade uses opacity only. Lighthouse CLS unchanged. |
| `npm run build` clean; tests | CI runs lint, test and build. |

Existing tests that must keep passing:

- `src/router.test.tsx`
- `src/pages/EnquirePage.test.tsx`
- `src/pages/TripDetailsPage.test.tsx`
- `src/data/trips.test.ts`
- `src/lib/format.test.ts`
- `src/tokens.test.ts`: new CSS must use tokens only; no `style={{`.

## Risks and open points

- **Reduced motion (asked the reporter to confirm, non-blocking).** "No reduce motion feature" is read as "no snow with reduce motion on". If it meant "don't handle reduce motion at all", that would drop two of the ticket's criteria and go against common accessibility practice. The plan keeps the handling until the reporter says otherwise. Showing a few still flakes instead would be a small change in the reduced-motion branch.
- **The ticket text still describes white flakes on night-blue.** After answer B the look is faint grey-blue flakes on cream. The site will feel wintry rather than like a "winter night". The ticket's description could be updated to match; the criteria don't need to change.
- **Snow shows only in the gaps.** Header, hero, cards, form and footer are opaque, so the snow is visible mainly around them. If that is too little, a later choice is to make some surfaces slightly translucent. Not planned here.
- **Flake visibility on cream.** The opacities (0.15–0.35) are a guess. Too faint and nobody sees the snow; too strong and it looks like dust. Settle by eye with the designer in step 6.
- **Crash page.** When a page crashes, the `errorElement` shows "Lost in the snow" without `Layout`, so there is no snow. Accepted; the five listed pages all have it.
- **Scroll-driven hero ticket.** It will also listen to scroll. The snow keeps its own listener and state, so the two don't share code.
- **Low-end phones.** Flake numbers are guesses until measured. If frames drop, lower the budget or skip the small band below 640px.
