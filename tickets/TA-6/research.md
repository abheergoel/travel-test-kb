# Research: TA-6 Set up the Trailmates website

## What exists today

- `travel-test-app` holds only `README.md` ("sf-101 … a test repozitory to connect app with github"). There is no `web/`
  folder, no `package.json`, no code, no tests, no CI config.
- `travel-test-kb` holds only `README.md` (a title) and this ticket's `questions.md` ("No questions yet").
- There are no product docs, conventions or earlier decisions in the knowledge base. Nothing says how the product is
  deployed, which Node version is used, or what the brand looks like beyond the ticket.

So this is a green-field start. Every pattern set here (routing, styling, data shape, tests) becomes the pattern later
tickets follow. The ticket says so: "Set the Christmas look once, so every later ticket uses it".

## What the ticket asks for

- A React + Vite + TypeScript site in `travel-test-app/web/`.
- Pages: Home, Trips, a trip's details, Enquire. All four reachable from the header.
- An unknown address shows a friendly "Lost in the snow" page.
- One place for colours (deep pine green, cranberry red, snow white, warm gold, night blue), fonts and spacing; buttons,
  header and footer built on it.
- A sample data file with 8 student trips. Each trip has: name, destination, days, price per student in ₹, months, age
  group, summary, highlights, day-by-day plan, what is included, a picture.
- `npm install` then `npm run dev` shows the site; `npm run build` passes with no errors or warnings.

## Constraints and risks

- **No backend.** Nothing in either repository serves data or receives enquiries. The Enquire page can't send anything
  yet. What it should do on submit is not stated.
- **Pictures.** No images exist in the repo. Pictures need a licence that allows use, or must be made in-house
  (for example simple SVG illustrations). Hot-linking stock sites makes the build depend on the network and on their terms.
- **Fonts.** Loading from Google Fonts adds a third-party request (privacy and offline dev). Self-hosting via npm
  packages avoids that.
- **Colour contrast.** Warm gold on snow white, and cranberry on pine green, are likely to fail WCAG AA for body text.
  The palette needs agreed pairings for text vs. decoration.
- **"No warnings" on build.** `tsc` strict errors and Vite warnings (for example large chunks, unresolved assets) both
  count. Large unoptimised pictures imported into the bundle can trigger size warnings.
- **Deploy path unknown.** If the site will be served from a sub-path (for example GitHub Pages under the repo name),
  Vite's `base` and the router's basename must match, and deep links like `/trips/xyz` need a fallback on the host.
- **Rupee formatting.** Indian grouping (₹1,25,000) differs from western grouping; `Intl.NumberFormat('en-IN')` handles it.
