# Plan: TA-6 Set up the Trailmates website

We start the Trailmates website from nothing in `travel-test-app/web/`: a Vite + React + TypeScript app with routing,
a single design-token file for the Christmas look, shared layout (header, footer) and buttons, the four pages, a
"Lost in the snow" page, and a typed file of 8 sample student trips. The aim is a base that later tickets extend without
re-deciding colours, fonts, spacing, routing or data shape. There is no backend yet. All data is local.

## Changes

### travel-test-app

All new, under `web/`:

| Path | What |
|---|---|
| `package.json`, `package-lock.json` | Scripts `dev`, `build` (`tsc -b && vite build`), `preview`, `test` (`vitest run`), `lint`. Deps: `react`, `react-dom`, `react-router-dom` (v7, library mode), `@fontsource/*` for the two fonts. Dev deps: `vite`, `@vitejs/plugin-react`, `typescript`, `vitest`, `jsdom`, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, `eslint` + `typescript-eslint` + `eslint-plugin-react-hooks`. |
| `.nvmrc` | Node 22 (LTS). Also `"engines": { "node": ">=20" }` in `package.json`. |
| `vite.config.ts` | React plugin; Vitest config (`environment: 'jsdom'`, setup file). `base` left at `/` (see open points). |
| `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` | Vite template defaults, `strict: true`. |
| `eslint.config.js` | Vite template flat config. |
| `index.html` | Title "Trailmates", meta description, favicon. |
| `src/main.tsx` | Imports `styles/global.css`, fonts, mounts `<RouterProvider>`. |
| `src/router.tsx` | `createBrowserRouter` with a root `Layout` route and children: `/` Home, `/trips` Trips, `/trips/:slug` TripDetails, `/enquire` Enquire, `*` NotFound. Root `errorElement` is also NotFound-style, so a crash never shows a blank page. |
| `src/styles/tokens.css` | **The one place** for the look. CSS custom properties on `:root`: colours (`--color-pine`, `--color-cranberry`, `--color-snow`, `--color-gold`, `--color-night`, plus derived roles `--color-bg`, `--color-text`, `--color-primary`, `--color-accent`, `--color-surface`, `--color-border`, `--color-focus`), fonts (`--font-heading`, `--font-body`), type scale (`--text-sm` … `--text-3xl`), spacing scale (`--space-1` … `--space-8`, 4px base), radii, shadows, max content width, one breakpoint value documented in a comment. |
| `src/styles/global.css` | Imports `tokens.css`; reset; body uses `--font-body`, `--color-bg`, `--color-text`; headings use `--font-heading`; visible focus ring; `prefers-reduced-motion` respected. |
| `src/components/Layout.tsx` (+ `.module.css`) | Header, `<main>` with `<Outlet/>`, Footer. Skip-to-content link. Scrolls to top on route change (`<ScrollRestoration/>`). |
| `src/components/Header.tsx` (+ `.module.css`) | Logo/wordmark "Trailmates" linking Home; `NavLink`s to Home, Trips, Enquire (active link styled). Trip details is reached from Trips (see note under Tests). On small screens the nav wraps below the logo; no hamburger needed for three links. |
| `src/components/Footer.tsx` (+ `.module.css`) | Short tagline, links to Trips and Enquire, © year. |
| `src/components/Button.tsx` (+ `.module.css`) | Variants `primary` (cranberry), `secondary` (pine outline), `ghost`; sizes `md`, `lg`. Renders `<button>` or, when given `to`, a router `<Link>` styled the same. |
| `src/components/TripCard.tsx` (+ `.module.css`) | Picture, name, destination, days, price, age group, link to details. Used by Home and Trips. |
| `src/pages/HomePage.tsx` | Hero with festive heading and "See our trips" / "Enquire" buttons; 3 featured trips (first 3 with `featured: true`, or first 3). |
| `src/pages/TripsPage.tsx` | Grid of all 8 `TripCard`s. No filters (not asked for). |
| `src/pages/TripDetailsPage.tsx` | Looks up `slug` in the trips data. Shows picture, name, destination, days, price per student, months, age group, summary, highlights list, day-by-day plan (ordered list, Day 1…N), what is included, and an "Enquire about this trip" button linking to `/enquire?trip=<slug>`. Unknown slug renders the NotFound page. |
| `src/pages/EnquirePage.tsx` | Form: name, school, email, phone, trip (select from the 8, preselected from `?trip=`), number of students, preferred month, message. Native HTML validation (`required`, `type="email"`). On submit: no network call; shows an on-page "Thank you" message (assumption, see open points). |
| `src/pages/NotFoundPage.tsx` | "Lost in the snow" heading, a friendly line, and buttons back to Home and Trips. Sets `document.title`. |
| `src/data/trips.ts` | `export const trips: Trip[]` with 8 trips. |
| `src/types/trip.ts` | The `Trip` type (see Data). |
| `src/lib/format.ts` | `formatInr(amount)` using `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR', maximumFractionDigits: 0 })`; `formatMonths(months)`. |
| `src/assets/trips/*.webp` (or `.svg`) | 8 pictures, each under ~150 KB, licence noted in `src/assets/trips/CREDITS.md`. |
| `src/test/setup.ts` | Imports `@testing-library/jest-dom/vitest`. |
| `src/**/*.test.tsx` | See Tests. |
| `web/README.md` | How to run, where the tokens live, rule "use tokens, never raw colours/sizes". |

Root `travel-test-app/README.md`: add a line pointing to `web/`.

### travel-test-kb

No changes needed by this ticket. Suggest (not required) a short `design-system.md` later, once the palette is agreed.

## Data

No database. One TypeScript type and one data file.

```ts
// src/types/trip.ts
export type Month = 'Jan' | 'Feb' | 'Mar' | 'Apr' | 'May' | 'Jun'
  | 'Jul' | 'Aug' | 'Sep' | 'Oct' | 'Nov' | 'Dec';

export interface TripDay { day: number; title: string; description: string; }

export interface Trip {
  slug: string;            // URL id, e.g. "himalayan-snow-camp"
  name: string;
  destination: string;
  days: number;            // equals itinerary.length
  pricePerStudentInr: number; // whole rupees
  months: Month[];         // months the trip runs
  ageGroup: { min: number; max: number }; // shown as "Ages 12–15"
  summary: string;
  highlights: string[];
  itinerary: TripDay[];    // the day-by-day plan
  included: string[];      // what is included
  image: { src: string; alt: string };
  featured?: boolean;
}
```

Eight trips, a mix of Indian destinations and lengths (for example Manali snow camp, Jaipur heritage, Kerala backwaters,
Rishikesh adventure, Darjeeling tea trails, Andaman marine, Ladakh stars, Goa science-and-coast). Content is sample text;
prices are made up and must be read as samples.

## Steps

1. **Scaffold.** `web/` from the Vite `react-ts` template; strict TS; ESLint; Vitest + Testing Library; `.nvmrc`.
   Remove template demo content. `npm run build` and `npm test` pass on an empty app.
2. **Design tokens and global styles.** `tokens.css`, `global.css`, self-hosted fonts. A temporary check page is not
   needed; Step 3 shows them.
3. **Layout, Header, Footer, Button.** Router with Layout and placeholder pages; NotFound page and catch-all route.
4. **Trip data.** `Trip` type, `trips.ts` with 8 trips, pictures and credits, `format.ts`. Data test.
5. **Trips and Trip details pages,** `TripCard`.
6. **Home page.**
7. **Enquire page.**
8. **Polish and checks.** Small-screen pass (360 px wide), keyboard pass, contrast check, `npm run build` warning-free,
   README.

Each step is one reviewable commit/PR.

## Tests

Vitest + React Testing Library, run with `npm test`. Pages are rendered with `createMemoryRouter` using the real route list
from `src/router.tsx`, so tests cover real routing.

| Acceptance criterion | What proves it |
|---|---|
| `npm install` then `npm run dev` shows the site; `npm run build` passes with no errors or warnings | Manual: fresh clone, `npm install`, `npm run dev`, open the URL. `npm run build` output checked for zero warnings. If CI is added later, run `npm ci && npm run lint && npm test && npm run build` there. |
| Four pages open from the header; unknown address shows "Lost in the snow" | `router.test.tsx`: clicking each header link shows that page's heading; from Trips, clicking a trip card opens its details page; visiting `/no-such-page` and `/trips/no-such-trip` shows "Lost in the snow". |
| Colours, fonts and spacing defined in one place and used everywhere | `tokens.test.ts`: reads all `src/**/*.css` except `tokens.css` and fails if it finds a hex/rgb/hsl colour or a `font-family` literal. Review check: no inline `style` colours in TSX. Spacing in `px` outside tokens is a review check (a strict test would flag legitimate `1px` borders). |
| Sample trips file has 8 trips with every field | `trips.test.ts`: length is 8; slugs unique; every field present and non-empty; `days === itinerary.length`; `pricePerStudentInr` a positive integer; `months` non-empty; `ageGroup.min <= max`; each `image.src` resolves and `image.alt` non-empty. |
| Extra | `format.test.ts`: `formatInr(125000)` gives `₹1,25,000`. `TripDetailsPage.test.tsx`: shows all fields of one trip. `EnquirePage.test.tsx`: `?trip=` preselects the trip; submit shows the thank-you message. |

No existing tests to keep passing (none exist).

## Risks and open points

- **Picture source and licence (non-blocking).** Assumption: use free-licence photos (for example Unsplash licence) stored in the repo with credits,
  resized to WebP. Alternative: in-house SVG illustrations. Asked to the designer.
- **Exact colour values and fonts (non-blocking).** Assumption: pine `#1F4D3A`, cranberry `#A4243B`, snow `#FAF8F3`,
  gold `#D4A64A`, night blue `#14213D`; headings in a serif display font (Fraunces), body in Inter, both self-hosted. Gold is used
  for accents and on dark backgrounds only, never as text on snow (fails contrast). Asked to the designer.
- **Enquire submit (non-blocking).** No backend exists. Assumption: on-page thank-you, nothing sent or stored, with a code comment that a later
  ticket connects it. Asked to the reporter, because users would think an enquiry was sent.
- **Deploy target (non-blocking).** Unknown host and path. Assumption: served at `/` with SPA fallback. If it goes to a
  sub-path, set Vite `base` and router `basename` together.
- **"No warnings" is strict.** Pictures and fonts must stay small; route-level `lazy()` is not needed at this size.
