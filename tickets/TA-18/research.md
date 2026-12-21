# Research: TA-18 Snowfall background across the website

## What the repositories hold today

- `travel-test-app` has one file, `README.md` ("sf-101 … a test repozitory to connect app with github"). There is **no `web/` folder**, no `package.json`, no pages, no styles and no tests.
- `travel-test-kb` has `README.md` (a title only) and `tickets/TA-18/questions.md` ("No questions yet"). It records no conventions, no design tokens and no earlier decisions.
- Searching both repositories for "TA-6" and "web" finds nothing besides this ticket's own folder.

## What this means

- The ticket "builds on TA-6 (the website set-up and its Christmas colours)". None of TA-6 is on this checkout. It may be unmerged, on another branch, or not built yet. **Unknown.**
- Because of that, I can't cite the router, the root layout, the colour tokens, the test set-up or the build tooling. The plan names the files TA-6 is expected to provide and marks them as assumptions.
- What I assume TA-6 delivers. It must be checked before building:
  - A React single-page app in `web/`, built with `npm run build` (the ticket names that command). Probably Vite and TypeScript.
  - One root layout or app shell that wraps every route: Home, Trips, a trip's page, Enquire and the "Lost in the snow" (not-found) page.
  - A night-blue page background, set as a CSS custom property or theme token (the "Christmas colours").
  - A unit test runner, probably Vitest with Testing Library and jsdom.

## Constraints from the ticket and the browser

- **One layer for every page.** It has to be mounted once in the root layout, above the router outlet. That keeps it from restarting on each navigation, and the not-found route gets it too.
- **Never blocks input.** The layer must take no pointer events. It must be hidden from assistive technology (it is decoration). It must sit below content in stacking order.
- **No layout jump.** The layer must be out of the document flow (fixed position, full viewport). Then it adds nothing to layout shift.
- **Performance.** One `<canvas>` with a `requestAnimationFrame` loop is the cheap choice. Hundreds of DOM or CSS-animated elements cost more. Further cost controls:
  - Cap the device pixel ratio.
  - Allocate flakes once, not per frame.
  - Read scroll position in a passive listener, not in layout-forcing calls.
- **Tab hidden.** Browsers already throttle `requestAnimationFrame` in hidden tabs. The ticket asks for an explicit pause, and a test for it. Use the `visibilitychange` event and `document.visibilityState`.
- **Reduce motion.** Use the `prefers-reduced-motion: reduce` media query. Listen for changes too, because the setting can be switched while the page is open.
- **Contrast.** The snow is white. Any white or light text placed directly on the page background may lose contrast where a flake passes behind it. Text on solid cards is not affected. TA-6's actual text colours are unknown.
- **Tests in jsdom.** jsdom has no canvas 2D context and no real `matchMedia` or animation frames. Tests need these mocked. Keeping the flake maths in a pure module makes most of it testable without a canvas.

## Risks

- The biggest is that TA-6 is missing. Every file path in the plan depends on it.
- What "scrolling makes the snow faster and thicker" means is open. It could follow how far down the page the visitor is, or how fast they are scrolling. These give different behaviour (see questions).
- Short pages, such as "Lost in the snow", may not scroll at all. There the snow stays at its calm level.
