# Research: TA-13 Pick the festive colour palette

The ticket has only a title and the description "Dummy ticket for the UI demo." It has no criteria, comments or answered questions. The description holds no instructions for the agent. There was nothing to ignore.

## A festive palette already exists

The Trailmates website (`travel-test-app/web/`, React + Vite + TypeScript) already has a Christmas palette. It lives in `web/src/styles/tokens.css`. The header comment calls that file "THE ONE PLACE for the Christmas look".

Palette tokens:

| Token | Value | Notes |
|---|---|---|
| `--color-pine` / `--color-pine-dark` | `#1f4d3a` / `#163a2b` | secondary (header, links, secondary buttons) |
| `--color-cranberry` / `--color-cranberry-dark` | `#a4243b` / `#861b2f` | primary (primary buttons, prices, card titles) |
| `--color-snow` | `#faf8f3` | page background, text on dark |
| `--color-white` | `#ffffff` | surfaces (cards, form) |
| `--color-gold` | `#d4a64a` | accent, focus ring |
| `--color-night` / `--color-night-soft` | `#14213d` / `#2b3a5c` | text, muted text, footer, hero |
| `--color-frost` | `#e7ece8` | alternate surface |
| `--color-border` | `#d9d4c7` | raw value, no palette name |

The role tokens (`--color-bg`, `--color-text`, `--color-primary`, `--color-accent`, `--color-focus`, `--color-on-dark`, …) map onto the palette in the same file.

The file has one rule of its own: "Gold is for accents and dark backgrounds only: gold text on snow fails contrast."

## How it is enforced

- `web/README.md` ("The look") says to use the tokens and never raw colours.
- `web/src/tokens.test.ts`:
  - fails if a `.css` file other than `tokens.css` contains a raw colour or a `font-family` that isn't a `var()`;
  - fails if a `.tsx` file uses an inline `style={{`;
  - checks that `tokens.css` defines `--color-pine`, `cranberry`, `snow`, `gold` and `night`, the two font tokens and `--space-1` to `--space-8`.
- Every component CSS file uses only role tokens: `components/*.module.css`, `pages/Page.module.css`, `styles/global.css`. A grep found no raw colours outside `tokens.css`.
- Raw hex values appear only in SVGs, which the test does not scan:
  - `public/favicon.svg` uses night, pine and gold, the same values as the tokens;
  - the trip illustrations in `src/assets/trips/*.svg` have their own colours.
- `index.html` has no `theme-color` meta tag.

## Where each colour is used

- Header (`components/Header.module.css`):
  - pine background with snow text and a gold bottom border;
  - the logo star is gold;
  - the **active nav link is gold text on pine**.
- Footer (`components/Footer.module.css`): night background, snow text, gold top border, **gold links on night**.
- Hero (`pages/Page.module.css` `.hero`, `.eyebrow`): night background with snow text and a **gold eyebrow**.
- Buttons (`components/Button.module.css`):
  - primary: cranberry with snow text, darker cranberry on hover;
  - secondary and ghost: pine.
- Focus (`styles/global.css`): `:focus-visible` draws a 2px outline in `--color-focus`, which is gold, on **every background**, light ones included.
- Form fields (`pages/Page.module.css` `.field input/select/textarea`): 1px `--color-border` on white.

## Contrast, worked out by hand from the token values

These are WCAG relative-luminance figures, rounded. Verify them with a checker before relying on them.

| Pair | Ratio | Need | Result |
|---|---|---|---|
| night text on snow | ~15:1 | 4.5 | pass |
| night-soft (muted) on snow / frost | ~10.6 / ~9.4:1 | 4.5 | pass |
| snow on cranberry (primary button) | ~6.8:1 | 4.5 | pass |
| snow on pine (header, secondary hover) | ~9.1:1 | 4.5 | pass |
| pine text on snow (links, secondary button) | ~9.1:1 | 4.5 | pass |
| gold on night (footer links, hero eyebrow) | ~7.1:1 | 4.5 | pass |
| **gold on pine (active header link, semibold body size)** | **~4.3:1** | 4.5 | **fail** |
| **gold focus ring on snow / white** | **~2.1:1** | 3 (non-text) | **fail** |
| **`--color-border` on white (form field edges)** | **~1.5:1** | 3 (non-text, field boundary) | **fail** |

## Constraints and risks

- Any palette change goes in `tokens.css` only. Otherwise `tokens.test.ts` fails.
- The test requires the five named palette tokens. Renaming or removing them means changing the test too.
- Other tickets build on this look. TA-18 (snowfall) assumes a night-blue background behind the page; today `--color-bg` is snow. A change of palette affects it.
- "Festive" isn't defined. The site is for school trips across India, and the code assumes Christmas. Other festive readings (Diwali, a general winter season, New Year) would mean a different palette.
- There is no visual-regression or contrast test today.
