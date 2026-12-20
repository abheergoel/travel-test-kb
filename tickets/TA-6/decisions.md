# Decisions: TA-6

- **Routing: React Router (library mode, `createBrowserRouter`).** The most common choice for a Vite SPA, and it
  supports error elements and memory routers for tests. Set aside: TanStack Router (less familiar), React Router
  framework mode (adds SSR/build tooling not asked for).
- **Styling: CSS custom properties in `src/styles/tokens.css` + CSS Modules per component.** No extra dependency, tokens
  readable from CSS and the browser, and easy to test that no raw colours appear elsewhere. Set aside: Tailwind (tokens
  would live in its config; a larger decision for later tickets), CSS-in-JS (runtime cost, extra dependency), a
  component library (would fight the custom Christmas look).
- **Fonts self-hosted via `@fontsource`.** No third-party request, works offline, no cookie/privacy questions. Set
  aside: Google Fonts link.
- **Trip data as a typed TypeScript module (`src/data/trips.ts`).** Type-checked at build and imported directly; easy
  to swap for an API later. Set aside: a JSON file in `public/` fetched at runtime (needs loading states for no gain now).
- **Trips are addressed by a `slug`, not a number id.** Readable, shareable URLs (`/trips/manali-snow-camp`).
- **Day-by-day plan stored as a list; `days` kept as its own field.** Keeps the ticket's field list; a test checks they
  match.
- **Age group stored as `{ min, max }`.** Lets later tickets filter by age; display text is derived.
- **Price as whole rupees (number), formatted with `Intl` `en-IN`.** Gives Indian digit grouping; no paise needed.
- **Unknown trip slug shows the same "Lost in the snow" page.** One friendly not-found experience.
- **Tests: Vitest + Testing Library.** Same config as Vite. Set aside: Jest (extra transform setup), Playwright
  (worth adding later; too much for the first ticket).
- **Header links: Home, Trips, Enquire.** Trip details has no meaningful header link without a chosen trip; it opens
  from Trips and Home. This is how "four pages open from the header" is read: see the question to the reporter.
