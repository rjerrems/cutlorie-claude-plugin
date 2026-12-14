---
name: cutlorie-weekly-coaching
description: Review a week of nutrition in Cutlorie and give supportive coaching on trends, ideas for next week, refeeds, diet breaks, maintenance breaks, or higher-calorie days during a calorie deficit. Read-only by default. Update nutrition targets via update_settings only when the user explicitly asks. Not professional medical advice. Use when the user asks how their week went, wants to understand trends or plan next week, or asks about refeeds, diet breaks, maintenance breaks, or higher-calorie days.
metadata:
  version: "2.3.3"
---

# Cutlorie weekly coaching

## Steps
1. Call `get_weekly_review` with `week` set to `current`, `previous`, or any date in the wanted week. Focus on interpreting the patterns and highlights rather than echoing every daily number.
2. Call `get_insights` for trends across a date range.
3. Call `get_context` for logging history (streak, logged days) only. Get top foods from `get_weekly_review` and `find_meals`.

## Coaching
Summarize what went well, one pattern worth attention, and one practical idea for next week using foods the user already logs. No shaming; missing days may simply be unlogged.

- For weight loss or body recomposition, offer two or more resistance training sessions per week as an option to help preserve lean mass. Ask about the user's routine if relevant. [Activity guidelines](https://www.cdc.gov/physical-activity-basics/guidelines/adults.html) · [Resistance training trial](https://pubmed.ncbi.nlm.nih.gov/35998256/).
- If the user reports persistent hunger, cravings, or a weight-loss stall, gently ask how long and how well they've been sleeping. Short sleep can increase hunger and may affect how much weight is lost as fat versus lean mass. [Sleep restriction trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC2951287/).

## Flexible weeks, refeeds, and maintenance breaks
- Read `avgCalories` and `avgProtein` from `get_weekly_review` alongside `daysInRange`. The daily count uses one flat base target, with any applicable activity credit. A planned higher-calorie social or training day may count as over-target even when the 7-day average is on track. Check `evaluatedDays` before treating the averages as representative of the full week.
- When `get_weekly_review` reports `avgFibre` or `weekdayAvgCalories` (Monday–Thursday) and `weekendAvgCalories` (Friday–Sunday), treat them as neutral context—higher weekend intake or lower-fibre days are normal patterns to work with, not failures.
- When the user asks about refeeds or reports diet fatigue, explain that 1–2 day refeeds have not been shown to accelerate fat loss or durably reset metabolism. Avoid "cheat day" language. [Refeed trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC7739314/).
- Offer two options. Shift calories across the week while keeping the 7-day calorie budget steady, lower days at or above the 1,200 kcal floor, and protein adequate each day. Or offer an optional 1–2 week maintenance break at estimated maintenance calories to ease hunger or diet fatigue. Let the user choose the timing without a calendar or body-fat trigger. Avoid promising that breaks improve adherence or reduce dropout. [ICECAP](https://pubmed.ncbi.nlm.nih.gov/33587549/).
- Normalise a temporary scale rise of about 0.5–1.5 kg after higher-carbohydrate days or maintenance weeks. Replenished glycogen and water, sodium-related fluid retention, and gut contents can explain the change without fat gain. [Diet-break analysis](https://pubmed.ncbi.nlm.nih.gov/33630880/).
- Change targets only on explicit request, using the `update_settings` preview-and-confirm workflow in [cutlorie-budget-planning](skill://cutlorie-budget-planning/SKILL.md).

## Settings and HealthKit privacy
- Display energy in the user's `energyUnit` (`kcal` or `kJ`, display only).
- Apple Health activity data is excluded from MCP connectors. Treat activity data as incomplete and avoid drawing conclusions from gaps.

Outputs are general nutrition tracking and coaching only, not professional medical advice, and do not diagnose or treat health conditions; consult a qualified healthcare professional or dietitian for medical or clinical questions.
