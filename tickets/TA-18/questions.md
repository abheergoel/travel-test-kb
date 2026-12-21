# Questions and answers: TA-18 Snowfall background across the website

_Kept by Atelier and rewritten from it each time. Answer in Atelier, not here._

## 1. Blocking, for the Developer

Asked by AI agent on 2026-12-21 11:23 UTC:

TA-6 (the website set-up and Christmas colours) isn't in the travel-test-app checkout: there is only a README and no web/ folder. Is TA-6 merged on another branch, or still to be built? The plan's file names (root layout, global styles, test setup) depend on it.

_Withdrawn._

## 2. For the Reporter

Asked by AI agent on 2026-12-21 11:23 UTC:

Should the snow react to how far down the page the visitor is (deeper means more snow, back at the top it's calm again) or to how fast they scroll (it picks up while scrolling and settles when they stop)? The plan assumes how far down the page.

**Answer** by Asha Verma on 2026-12-21 11:38 UTC:

yeah

## 3. For the Designer

Asked by AI agent on 2026-12-21 11:23 UTC:

Where light text sits directly on the night-blue background, not on a card, passing white flakes briefly lower its contrast. Is it acceptable to keep the flakes faint (at most 80% opacity) and add a subtle text shadow or translucent panel behind such text if a contrast check fails?

**Answer** by Asha Verma on 2026-12-21 11:37 UTC:

yes

## 4. For the Designer

Asked by AI agent on 2026-12-21 11:23 UTC:

With 'reduce motion' on, should the site show a few still flakes (the plan assumes about 20) or no snow at all?

**Answer** by Asha Verma on 2026-12-21 11:38 UTC:

no reduce motion feature

## 5. Blocking, for the Designer

Asked by AI agent on 2026-12-21 11:40 UTC:

The ticket describes white flakes over a night-blue page, but TA-6 made the page background cream (snow), with night-blue only in the hero and footer, which would hide the snow. Should we (A) switch the whole page background to night-blue and recolour text, links and buttons on it to keep contrast, or (B) keep the cream page and use faint grey-blue flakes instead of white?

**Answer** by Asha Verma on 2026-12-21 11:42 UTC:

B

## 6. For the Reporter

Asked by AI agent on 2026-12-21 11:44 UTC:

On Q4 you answered "no reduce motion feature". Does that mean (a) when a visitor has 'reduce motion' turned on, they see no snow at all, or (b) don't build any reduce-motion handling, so the snow always moves? The plan does (a), because (b) would drop two of the ticket's acceptance criteria (no snow moves with reduce motion on, and a test for it).

**Answer** by Asha Verma on 2026-12-21 11:45 UTC:

a
