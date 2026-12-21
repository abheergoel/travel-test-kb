# Plan: TA-13 Pick the festive colour palette

The website already has a Christmas palette in `web/src/styles/tokens.css`: pine, cranberry, snow, gold and night. This plan adopts it as the festive palette. It adds no new colours.

Three places fail WCAG AA today:

- the active header link (gold on pine);
- the focus ring on light backgrounds (gold on snow or white);
- the form field borders.

The plan fixes these with role tokens and adds an automated contrast test so the palette stays accessible. It also records the palette in the knowledge base.

> **Assumption, to be confirmed by the reporter:** "festive" means the existing Christmas look. If they want a different festival or a new set of colours, the **Changes** section is replaced by new values in `tokens.css`. The contrast test and the KB note still apply.

## Changes

### travel-test-app

- `web/src/styles/tokens.css`
  - Add the palette token `--color-stone: #7a7466`, a warm grey. It reaches about 4.6:1 on white and 4.4:1 on snow. *(Value to confirm with the designer.)*
  - Change `--color-border` to name its palette value: add `--color-sand: #d9d4c7` and set `--color-border: var(--color-sand)`. The colour stays the same, for cards and the form panel.
  - Add the role token `--color-border-strong: var(--color-stone)` for the edges of form fields.
  - Set `--color-focus: var(--color-night)` as the default. On light backgrounds this gives about 15:1.
  - Add the role token `--color-focus-on-dark: var(--color-gold)`.
  - Add `--color-nav-active: var(--color-on-dark)` for the active header link (see the Header entry).
  - Update the header comment:
    - list the role pairs that are allowed for text;
    - say that gold text is allowed on night only;
    - say that on pine, gold is for borders and decoration only.
- `web/src/components/Header.module.css`
  - `.active`: text `var(--color-nav-active)` (snow), keeping the gold underline `border-bottom-color: var(--color-accent)`. Snow on pine is about 9:1.
  - `.header`: add `--color-focus: var(--color-focus-on-dark);` so focus rings in the header stay gold.
- `web/src/components/Footer.module.css`, `.footer`: add `--color-focus: var(--color-focus-on-dark);`.
- `web/src/pages/Page.module.css`
  - `.hero`: add `--color-focus: var(--color-focus-on-dark);`.
  - `.field input, .field select, .field textarea`: border `var(--color-border-strong)`.
- `web/src/styles/global.css`: no change. `:focus-visible` already reads `var(--color-focus)`, and the local overrides cascade into it.
- `web/src/tokens.test.ts`
  - Add `'stone'` to the required palette names.
  - Add the contrast test described under Tests.
- `web/index.html`: add `<meta name="theme-color" content="#1f4d3a">` (pine) so mobile browser chrome matches the header. *(Optional; this is a raw value outside the CSS, which the test does not scan. Drop it if the team prefers.)*

### travel-test-kb

- Add a page `design/palette.md`. It holds:
  - the palette table: name, hex, role;
  - the allowed text/background pairs with their ratios;
  - the rule that gold text goes on night only;
  - the focus-ring rule: night on light backgrounds, gold on dark ones;
  - a pointer to `tokens.css` as the source of truth.

## Data

None.

## Steps

1. Get the reporter to confirm the palette (see Questions). If it changes, replace the hex values in `tokens.css` first and re-run step 2.
2. Add the contrast test to `tokens.test.ts`. It should fail on the three known pairs, which shows the test works.
3. Change the tokens and the Header, Footer and Page CSS. The test now passes.
4. Optional: add the `theme-color` meta tag.
5. Check by hand on Home, Trips, a trip page and Enquire:
   - tab through each page to see the focus ring on light and dark areas;
   - look at the active nav link and the form fields;
   - look at a phone width below 640px.
6. Add the KB palette page.

## Tests

- **New: contrast test in `tokens.test.ts`.**
  - Parse the `--name: value;` pairs from `tokens.css`.
  - Resolve `var(--x)` chains to hex.
  - Compute WCAG contrast with a small helper of about 15 lines in the test file. No new dependency is needed.
  - Assert these pairs:
    - text, at 4.5 or more:
      - `text` on `bg`, `surface` and `surface-alt`;
      - `text-muted` on `bg`, `surface` and `surface-alt`;
      - `on-primary` on `primary` and on `primary-hover`;
      - `on-dark` on `secondary`, `secondary-hover` and `night`;
      - `secondary` on `bg` and on `surface` (links, secondary buttons);
      - `primary` on `surface` (card prices and titles);
      - `accent` on `night` (footer links, eyebrow);
      - `nav-active` on `secondary`.
    - non-text, at 3 or more:
      - `focus` on `bg` and on `surface`;
      - `focus-on-dark` on `secondary` and on `night`;
      - `border-strong` on `surface`.
- **Existing tests that must keep passing:**
  - `tokens.test.ts`: no raw colours or fonts outside `tokens.css`, no inline styles, required tokens present;
  - `router.test.tsx`, `pages/*.test.tsx`, `data/trips.test.ts`, `lib/format.test.ts`.
  - The page tests check roles and text, not colours. They should not change.
- `npm run lint` and `npm run build` stay clean.

## Risks and open points

- **Which festival** (blocking question to the reporter). The plan assumes the current Christmas palette. A different festival means new hex values and a new check of every pair, though the plan's structure stays.
- **Active link style** (designer). The plan uses snow text with a gold underline. The other option is a lighter gold token, around `#e2bd6e`, which gives about 5.3:1 on pine (an estimate) but adds a palette colour.
- **Focus ring colour** (designer). Night on light backgrounds is my choice. Cranberry would also pass, at about 6.8:1 on snow, but it could read as an error state.
- **`--color-stone` value** is my choice. The designer may prefer a different grey that still reaches 3:1.
- **Contrast ratios** in `research.md` were worked out by hand. The new test is the real check.
- **TA-18 snowfall** assumes a night-blue page background, while `--color-bg` is snow today. This ticket doesn't change `--color-bg`. If TA-18 changes it, the contrast test will flag any pair that breaks.
- **Trip SVG colours** are outside the token system and outside this ticket.
