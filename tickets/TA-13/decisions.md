# Decisions: TA-13 Pick the festive colour palette

## Keep the existing Christmas palette
- **Choice:** adopt pine, cranberry, snow, gold and night from `tokens.css` as the festive palette.
- **Why:**
  - it is already built and tested, and used by every component;
  - the favicon matches it;
  - other tickets (TA-18) build on it.
- **Set aside:** designing a new palette. That would only make sense if the reporter means a different festival. The question is asked.

## Fix the contrast failures with role tokens, not new component colours
- **Choice:** add `--color-border-strong`, `--color-focus-on-dark` and `--color-nav-active`, plus the palette names `stone` and `sand`, all in `tokens.css`.
- **Why:** this follows the "one place" rule and the test that enforces it.
- **Set aside:** fixing each component with its own value. `tokens.test.ts` forbids that.

## Focus ring: night by default, gold inside dark areas
- **Choice:** `--color-focus` is night. The header, footer and hero redefine it locally as gold.
- **Why:**
  - gold on snow is about 2.1:1, below the 3:1 needed for focus indicators;
  - CSS custom properties cascade, so `global.css` needs no change.
- **Set aside:**
  - a double ring (gold plus a night halo), which is more complex;
  - cranberry, which could read as an error.

## Active header link: snow text with a gold underline
- **Choice:** snow text on pine, about 9:1, keeping the gold underline as the marker.
- **Why:** gold text on pine is about 4.3:1, just under AA. A new lighter gold would add a colour to the palette.
- **Set aside:** a lighter gold token. The designer may still prefer it.

## Contrast check as a unit test, with no new dependency
- **Choice:** a small WCAG luminance helper inside `tokens.test.ts` that reads `tokens.css`.
- **Why:**
  - it matches how the existing token test works, by reading the file;
  - it keeps the palette honest whenever a value changes.
- **Set aside:**
  - an npm contrast library;
  - axe or Playwright colour checks. The app has no e2e setup.
