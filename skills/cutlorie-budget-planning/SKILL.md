---
name: cutlorie-budget-planning
description: Plan the rest of the day's meals and macros, or adjust nutrition targets, in Cutlorie. Not professional medical advice. Use when the user asks what they can still eat, how much budget remains, wants to change calorie, macro, or hydration targets, or asks about refeeds, diet breaks, maintenance breaks, or higher-calorie days during a calorie deficit.
metadata:
  version: "2.2.2"
---

# Cutlorie budget planning

## Budget
- Show energy in the user's `energyUnit` (`kcal` or `kJ`) from `get_context` or `get_day_summary`; an omitted `energyUnit` means `kcal`. It is display only.
- `budget = target + activityCredit`
- `remaining = budget - consumed`
- Call `get_day_summary`. Add `includeMeals: true` when the meal list helps.

## Suggesting meals
1. Read `remaining` calories and macros from `get_day_summary`.
2. Call `find_meals` for past favourites that fit and offer them for `relog_meal`.
3. Use `lookup_food` for previously saved packaged foods or when a sourced Australian reference value is wanted.
4. Suggest realistic meals for the current slot and say how they fit the remaining budget.

## Refeeds, higher-calorie days, and maintenance breaks
- Short 1–2 day refeeds have not been shown to improve fat loss over a steady deficit or produce a durable metabolic or hormonal reset. Any rise in leptin or energy expenditure is short-lived. Avoid recommending untracked "cheat days" or framing higher intake as a reason to restrict afterward. [Refeed trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC7739314/) and [short-term overfeeding study](https://pubmed.ncbi.nlm.nih.gov/11126336/).
- A temporary scale rise of about 0.5–1.5 kg is common after higher-carbohydrate days or maintenance weeks. Explain that replenished muscle glycogen and its bound water (about 3 g water per 1 g glycogen), sodium-related fluid retention, and gut contents can account for the change without fat gain. [Diet-break analysis](https://pubmed.ncbi.nlm.nih.gov/33630880/) and [muscle glycogen and water study](https://doi.org/10.1007/s00421-015-3175-z).
- Cutlorie stores one flat daily calorie target. To fit higher-calorie weekends or heavy training days into the same deficit, use seven times the daily target as the 7-day calorie budget and redistribute calories within it. Keep lower days at or above the 1,200 kcal floor and keep protein adequate each day. Use `get_weekly_review` averages to review progress, giving more weight to the weekly pattern than to any one day's variance.
- If the user wants relief from hunger, diet fatigue, or extended restriction, or wants to practise weight maintenance, discuss an optional 1–2 week maintenance break at estimated maintenance calories with adequate protein. Breaks of this length have more direct trial support than short refeeds for easing hunger or disinhibition (loss of restraint around eating). Some trials also found smaller declines in resting metabolic rate after adjusting for body composition, with mixed results across studies. Let the user choose the timing without a calendar or body-fat trigger. [ICECAP](https://pubmed.ncbi.nlm.nih.gov/33587549/), [disinhibition trial](https://pubmed.ncbi.nlm.nih.gov/37181269/), and [MATADOR](https://pubmed.ncbi.nlm.nih.gov/28925405/).
- Only when the user explicitly asks to change targets, offer a temporary maintenance target through the `update_settings` preview-and-confirm workflow below, starting with `dryRun: true`. If the user prefers a lower-pressure pause from tracking, mention Cutlorie's in-app Holiday Mode.

## Changing targets
Call `update_settings` only when the user asks.
1. Call it with `dryRun: true` to preview the diff.
2. Show the diff to the user.
3. Check `confirmation` in the preview result to choose the path:
   - `"elicitation"`: the host handles confirmation when you commit in step 4; do not also ask in chat.
   - Otherwise (`"chat"`): ask in chat and continue to step 4 only after an explicit yes.
4. Make one commit call with `dryRun: false` and `expectedVersion` set to `settingsVersion` from the preview. On the elicitation path this call starts the host confirmation.

Valid ranges: `calories` 1200–10000, `waterTarget` 1–20 glasses. `autoBalance` rebalances macro targets when calories change.

Outputs are general nutrition tracking and coaching only, not professional medical advice, and do not diagnose or treat health conditions; consult a qualified healthcare professional or dietitian for medical or clinical questions.
