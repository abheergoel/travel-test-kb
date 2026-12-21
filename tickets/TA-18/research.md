# Research: TA-18 Snowfall background across the website

_Third run. On the first run TA-6 was missing. It landed before the second run, and the paths below are real. This run adds the answers to questions 2–5 (see "Answers so far" at the end). The code facts have not changed._

## The app today (TA-6)

- React 19, React Router 7, Vite 8, TypeScript 6 (`web/package.json`). Scripts:
  - `build`: `tsc -b && vite build`
  - `test`: `vitest run`
  - `lint`: `eslint .`
- No animation, canvas or particle library. No state library. Styling is CSS Modules per component, plus `src/styles/global.css` and `src/styles/tokens.css`.
- Entry: `src/main.tsx` renders `<RouterProvider>` inside `<StrictMode>`. In development StrictMode runs every effect twice, so effect cleanup must be complete.

### Routes and the one shared layout

- `src/routes.tsx`: one parent route `/` with `element: <Layout />`. Its children are Home (index), `trips`, `trips/:slug`, `enquire` and `*` (`NotFoundPage`, "Lost in the snow").
- `src/router.test.tsx` shows that `/trips/no-such-trip` also shows "Lost in the snow", with the header still there. So it renders inside `Layout`.
- `errorElement: <NotFoundPage />` sits on the parent route. When a page crashes, the not-found page renders **without** `Layout`, so there is no header and no snow. This is an edge case, not one of the five pages in the criteria.
- `src/components/Layout.tsx`: `div.shell` > skip link, `<Header />`, `main#main` > `<Outlet />`, `<Footer />`, `<ScrollRestoration />`. This is the single place where a layer can be mounted for every page. It stays mounted across navigation.
- `src/components/Layout.module.css`: `.shell` is a flex column with `min-height: 100vh`. It has no position, no z-index and no background. The skip link uses `position: absolute; z-index: 10`.

### Colours: the page is cream, not night-blue

- `src/styles/tokens.css` ("THE ONE PLACE for the Christmas look"):
  - `--color-bg: var(--color-snow)` (#faf8f3, cream white)
  - `--color-text: var(--color-night)` (#14213d)
  - `--color-text-muted: var(--color-night-soft)` (#2b3a5c)
  - links and secondary buttons use pine (#1f4d3a)
  - `--color-on-dark: snow` is used on dark blocks
- `global.css` paints `body` with `--color-bg`. **The site's page background is cream, not night-blue.** Night-blue appears only in opaque blocks:
  - the footer (`Footer.module.css`, `--color-night`)
  - the Home hero (`Page.module.css .hero`)
  - the header is pine (`Header.module.css`)
- The ticket says "over the site's night-blue background" and "soft white flakes". **On today's page, white flakes on cream would be all but invisible.** The ticket and the code disagree. This changes the plan (see `plan.md`, Risks, and the new question).
- Opaque blocks hide anything behind them: the header, hero, footer, trip cards (`TripCard.module.css`, white surface), the Enquire form (`.form`, white surface) and the facts boxes. Snow placed behind the content shows only in the gaps between these blocks.
- Text that sits directly on the page background includes the page `h1`s, `.lead` on Trips, the text on the trip page, the "Lost in the snow" section and the Enquire intro. Today it is night-blue on cream.

### Rules the change must follow

- `src/tokens.test.ts`:
  - fails if any `.css` file other than `tokens.css` contains a raw colour (`#…`, `rgb(`, `hsl(`) or a raw `font-family`;
  - fails if any `.tsx` contains `style={{`.
  - So the flake colour must be a token, and the canvas cannot be sized or coloured with inline styles.
- The `web/README.md` says the same: use tokens, never raw colours or sizes.
- The breakpoint is 640px. Small screens are below it (`tokens.css` comment).
- `global.css` already has a `prefers-reduced-motion: reduce` block that cuts every CSS animation and transition to 0.01ms. A CSS fade-in of the canvas is covered by it. The JS animation loop is not.

### Tests

- Vitest with jsdom. `vite.config.ts` sets `setupFiles: ['./src/test/setup.ts']` and `css.modules.classNameStrategy: 'non-scoped'`, so class names in tests are the literal names from the CSS file.
- `src/test/setup.ts` imports jest-dom, stubs `window.scrollTo` (for `<ScrollRestoration/>`) and runs `cleanup` after each test.
- `src/test/renderRoute.tsx` renders the real route list in a memory router. `router.test.tsx` and the page tests (`EnquirePage.test.tsx`, `TripDetailsPage.test.tsx`) all use it. **Every one of them renders `Layout`, so once the snow is mounted, every existing test mounts it too.**
  - jsdom has no `window.matchMedia`. Calling it throws.
  - jsdom's `HTMLCanvasElement.prototype.getContext` returns null and logs a "not implemented" error.
  - So `setup.ts` needs global stubs, or the existing tests will break or get noisy.
- ESLint uses `eslint-plugin-react-hooks` recommended, so effect dependencies are checked.

## Constraints from the ticket and the browser

- **One layer for every page**: mount it in `Layout`.
- **Never blocks input**: the layer takes no pointer events, is `aria-hidden`, and stacks below the content.
- **No layout jump**: the layer is `position: fixed`, so it is out of the flow. The fade-in uses opacity only.
- **Performance**: one `<canvas>` and one `requestAnimationFrame` loop.
  - Allocate flakes once.
  - Cap the device pixel ratio.
  - Use a passive scroll listener.
- **Tab hidden**: listen for `visibilitychange` and check `document.visibilityState`.
- **Reduce motion**: use the `(prefers-reduced-motion: reduce)` media query, and react to its `change` event.

## Risks

- **Background colour conflict** (above). It is the biggest open point.
- **Little visible area.** With opaque header, hero, cards and form, snow shows only in the gaps, even on a dark page.
- **Short pages.** "Lost in the snow" may not scroll, so the snow stays at its calm level there.
- **Overlap with the scroll-driven hero ticket** (out of scope here). It will probably also listen to scroll and change the Home hero. Keep the snow's scroll handling inside its own component so the two don't collide.

## Answers so far (Asha Verma, 2026-12-21)

- **Q5, background: "B".** The page stays cream. Flakes are faint grey-blue, not white. No other colour roles change. This settles the biggest open point.
- **Q2, what scroll means: "yeah".** The question offered two options, so a plain "yeah" doesn't strictly pick one. We read it as agreeing with the plan's stated assumption: the snow depends on how far down the page the visitor is. We won't ask again.
- **Q3, contrast mitigations: "yes".** A text shadow or translucent panel is allowed if a check fails. With variant B this is unlikely to be needed. A rough estimate (to be checked by hand): a night-soft flake at 0.35 opacity on cream gives about #b2b6be behind text where it overlaps. Night text on that is about 7.8:1 and muted text about 5.5:1. Both pass AA (4.5:1).
- **Q4, reduced motion: "no reduce motion feature".** This answer can be read two ways:
  - "no snow at all when reduce motion is on" (one of the two options offered); or
  - "don't build reduced-motion handling".
  The second reading conflicts with two of the ticket's criteria (no snow moves with reduce motion on, and a test for it). The first reading fits them ("a few still flakes or none"). The plan uses the first reading and asks the reporter to confirm.

## Colours available for the flakes

- `--color-night-soft` (#2b3a5c) and `--color-night` (#14213d) are the grey-blue options in the palette (`tokens.css`). `--color-border` (#d9d4c7) is warm, not blue. The plan uses `--color-night-soft` at low opacity, so no new palette colour is needed.
