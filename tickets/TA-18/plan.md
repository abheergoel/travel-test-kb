# Plan: TA-18 Snowfall background across the website

We add one decorative snowfall layer to the Trailmates website in `travel-test-app/web/`. It is a single full-screen `<canvas>`, mounted once in `src/components/Layout.tsx`, so every page has it and it doesn't restart when the visitor navigates. It sits behind all content and takes no clicks. It gets a little faster and thicker as the visitor scrolls down. It pauses when the tab is hidden and stays still when the device asks for reduced motion.

> **Revised now that TA-6 has landed.** All paths below are real. One new open point changes part of the plan. The ticket assumes a night-blue page background, but TA-6's page background is cream (`--color-bg: var(--color-snow)` in `src/styles/tokens.css`). White flakes would not show on it. Steps 1–5 are the same either way. Step 6 has two variants, A and B, and the designer's answer picks one (see Risks).

## Changes

### travel-test-app (`web/`)

**New: `src/components/snowfall/`**

- `snowEngine.ts`: pure TypeScript, no React and no DOM.
  - `createFlakes(count, width, height, random)` builds a fixed pool of flakes. Each flake has x, y, radius, speed, drift phase and opacity. There are three size bands:
    - small: radius 1–1.5px, slow, opacity about 0.4
    - medium: radius 2–2.5px
    - large: radius 3–4px, fastest, opacity at most 0.8
  - Speed grows with radius, so larger flakes look nearer.
  - `stepFlakes(flakes, dtMs, intensity, width, height)` moves each flake down by speed × dt × (1 + 0.5 × intensity). It adds a small sideways sine drift. A flake that leaves the bottom goes back to the top at a random x. `dtMs` is capped at about 50ms, so a long frame gap doesn't make flakes jump.
  - `activeCount(poolSize, intensity)` returns how many flakes of the pool are drawn: 60% at intensity 0, 100% at 1. "Thicker" means drawing more of the same pool, with nothing allocated while scrolling.
  - `flakeBudget(width)` gives the pool size: 60 below 640px wide (the site's breakpoint) and 150 otherwise. These numbers are starting points; tune them on real devices.
  - `scrollIntensity(scrollY, scrollHeight, viewportHeight)` returns 0–1, how far down the page the visitor is. It returns 0 when the page can't scroll.
  - `STILL_FLAKES = 20` is the number of flakes shown with reduced motion.
- `Snowfall.tsx` exports `Snowfall()`.
  - It renders `<canvas className={styles.snowfall} aria-hidden="true" />`. No inline styles (`tokens.test.ts` forbids `style={{`).
  - In one `useEffect`:
    - Get the 2D context. If it is null, do nothing. This is also the path jsdom takes in existing tests.
    - Read the flake colour once with `getComputedStyle(canvas).color`. The CSS sets it from a token, so no raw colour is written in TypeScript.
    - Size the canvas to the viewport × `min(devicePixelRatio, 2)` and build the pool.
    - Run the moving or still mode based on `matchMedia('(prefers-reduced-motion: reduce)')`.
  - Moving mode: a `requestAnimationFrame` loop.
    - Each frame, the drawn intensity moves about 5% towards the target intensity, so changes are gentle.
    - Then call `stepFlakes` and draw soft circles with `globalAlpha` set to each flake's opacity.
  - Still mode: draw `STILL_FLAKES` flakes once and start no loop.
  - Listeners:
    - `scroll`, passive: computes only the target intensity;
    - `resize`, debounced about 150ms: resizes the canvas and rebuilds the pool;
    - `visibilitychange`: hidden cancels the frame; visible resets the frame clock and requests a frame again;
    - the reduced-motion query's `change`: switches between the moving and still modes.
  - After the first draw, add the `ready` class to start the fade-in. Use a ref and `classList`, not state, to avoid a re-render.
  - Cleanup removes every listener and cancels the frame. It must be safe under StrictMode's double effect.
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
  - This gives the shell its own stacking context. The canvas at `z-index: -1` then paints above the body background but below all of the shell's content, with no z-index on any other element.
  - The skip link (`z-index: 10`) still sits on top.
- `src/styles/tokens.css`: add the role `--color-flake` (value per step 6).
- `src/test/setup.ts`: add global stubs, so every test that renders `Layout` keeps working:
  - `window.matchMedia` returns `matches: false` with `addEventListener`/`removeEventListener`;
  - `HTMLCanvasElement.prototype.getContext` returns a small fake 2D context (`clearRect`, `beginPath`, `arc`, `fill`, `setTransform`, and settable `fillStyle`/`globalAlpha`).
  - Handwritten stubs, so there is no new dependency.
- Step 6 changes `tokens.css`, and in variant A a few module CSS files. See step 6.

### travel-test-kb

- After the ticket is built, add a short note on the snowfall layer to the KB:
  - where it is mounted;
  - the stacking rule (`.shell` isolates, the snow is at -1);
  - the `--color-flake` token;
  - the reduced-motion behaviour.

## Data

None. No API, storage or messages.

## Steps

1. `snowEngine.ts` and `snowEngine.test.ts`. Pure maths, reviewable alone.
2. Stubs in `src/test/setup.ts`. Run `npm test`: everything still passes.
3. `Snowfall.tsx` and `Snowfall.module.css` with the moving loop, resize and fade-in. Mount it in `Layout.tsx`, add the `.shell` stacking rule, and add `--color-flake` with a temporary value of `var(--color-white)`.
4. Scroll intensity and its smoothing.
5. The pause when hidden and the reduced-motion mode, each with its tests in `Snowfall.test.tsx`.
6. Background and flake colour, as the designer decides:
   - **Variant A: night-blue page (what the ticket describes).**
     - In `tokens.css`, set `--color-bg: var(--color-night)` and `--color-flake: var(--color-snow)`.
     - Make text that sits directly on the page light. Set `body` text to `var(--color-on-dark)`, and add a light muted role (for example `--color-text-muted-on-dark: var(--color-frost)`) for `.lead`.
     - Give surfaces their dark text back: `.card` in `TripCard.module.css`, and `.form`, `.facts` and `.thanks` in `Page.module.css` set `color: var(--color-text)`.
     - Fix pine-on-night items: links in `global.css` become gold, like the footer, and `.secondary` and `.ghost` buttons on the page use `--color-on-dark`, like `.heroActionSecondary`. Pine on night is about 1.6:1 and fails AA.
     - Check every page's contrast. This step re-themes TA-6's pages, so review it as its own change.
   - **Variant B: keep the cream page.**
     - Set `--color-flake: var(--color-night-soft)`, with flake opacity lowered to about 0.15–0.35. The flakes become faint grey-blue, not white.
     - No other CSS changes.
7. Check by hand on a laptop and a phone:
   - frame rate in the DevTools performance panel;
   - contrast with the snow running;
   - Lighthouse CLS unchanged from TA-6.
   Then tune `flakeBudget`. Run `npm run lint`, `npm test` and `npm run build` with no warnings.

## Tests

| Acceptance criterion | Proof |
|---|---|
| Snow behind every page | `Snowfall.test.tsx`, using `renderRoute` like `router.test.tsx`: for `/`, `/trips`, `/trips/ladakh-stars`, `/enquire` and `/no-such-page`, exactly one `canvas.snowfall` is in the document. Navigating from Home to Trips with `userEvent` keeps the same canvas element (not remounted). |
| Never blocks text, links, buttons, fields | Test: the canvas has `aria-hidden="true"`; `Snowfall.module.css` contains `pointer-events: none`. jsdom doesn't apply CSS, so read the file like `tokens.test.ts` does. The existing `router.test.tsx` and `EnquirePage.test.tsx` click links and type in fields with the snow mounted. Manual: click and type on a real browser while it snows. |
| Faster and thicker going down, calmer going up | `snowEngine.test.ts`: `scrollIntensity` is 0 at the top, 1 at the bottom, and 0 when the page can't scroll. `activeCount` grows with intensity. One `stepFlakes` moves a flake further at intensity 1 than at 0. |
| Sizes; larger faster; sideways drift | `snowEngine.test.ts` with a seeded random: all three bands are present; the mean speed of large > medium > small; x changes across steps. |
| ~60 fps; fewer flakes on small screens | `flakeBudget(375) < flakeBudget(1440)`, and `flakeBudget(375) <= 60`. Manual frame-rate check on a laptop and a mid-range phone. |
| Pauses when hidden | `Snowfall.test.tsx` with `vi.spyOn(window, 'requestAnimationFrame')` and `cancelAnimationFrame`. Set `document.visibilityState` to "hidden" (with `Object.defineProperty`) and dispatch `visibilitychange`: `cancelAnimationFrame` is called and no new frame is requested. Back to "visible": a frame is requested again. |
| Reduce motion: no snow moves | `Snowfall.test.tsx`: with `matchMedia` returning `matches: true`, `requestAnimationFrame` is never called, and `arc` is called `STILL_FLAKES` times. Firing the query's `change` with `matches: true` while moving cancels the loop. |
| WCAG AA contrast; no jump | Manual contrast check of text on the page background with flakes passing behind, on each page (and after step 6A, every recoloured item). The canvas is fixed, and the fade uses opacity only. Lighthouse CLS unchanged. |
| `npm run build` clean; tests | CI runs lint, test and build. |

Existing tests that must keep passing:

- `src/router.test.tsx`
- `src/pages/EnquirePage.test.tsx`
- `src/pages/TripDetailsPage.test.tsx`
- `src/data/trips.test.ts`
- `src/lib/format.test.ts`
- `src/tokens.test.ts`: new CSS must use tokens only; no `style={{`.

## Risks and open points

- **Background colour (new, blocking).** The ticket describes white flakes over a night-blue page. TA-6's page is cream, with night-blue only in the header area, hero and footer, which are opaque and hide the snow.
  - Variant A matches the ticket, but it re-themes every page and touches TA-6's colour roles.
  - Variant B is small, but the snow is faint grey-blue, not white, and the site won't "feel like a winter night".
  - Asked the designer. Steps 1–5 can be built meanwhile.
- **Snow shows only in the gaps.** Header, hero, cards, form and footer are opaque, so the snow is visible mainly around them. If that is too little, a later choice is to make some surfaces slightly translucent. Not planned here.
- **What scroll means** (asked earlier, unanswered). The plan assumes how far down the page. Scroll speed would change only `scrollIntensity`, plus a decay.
- **Contrast of text directly on the background** (asked earlier, unanswered). It matters mostly in variant A. The mitigations are flake opacity of at most 0.8, and a subtle shadow or translucent panel where a check fails.
- **Reduced motion: still flakes or none** (asked earlier, unanswered). The plan assumes 20 still flakes; setting `STILL_FLAKES = 0` switches to none.
- **Crash page.** When a page crashes, the `errorElement` shows "Lost in the snow" without `Layout`, so there is no snow. Accepted; the five listed pages all have it.
- **Scroll-driven hero ticket.** It will also listen to scroll. The snow keeps its own listener and state, so the two don't share code.
- **Low-end phones.** Flake numbers are guesses until measured. If frames drop, lower the budget or skip the small band below 640px.
