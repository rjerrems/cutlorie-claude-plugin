---
name: cutlorie-meal-logging
description: Log meals from food and drink descriptions, meal photos, or previous entries in Cutlorie. Edit, delete, or restore logged meals, add or overwrite water intake, and save packaged foods to the personal food library. Use when the user says what they ate or drank, shares a meal photo, repeats a meal, or asks to log water or correct, delete, or restore an entry.
metadata:
  version: "3.1.4"
---

# Cutlorie meal logging

## Workflow
1. **Repeats first.** Call `find_meals`, then `relog_meal` with `sourceId` (and `servings` to scale).
2. **Look up saved foods or reference values.** Use `lookup_food` for previously saved packaged foods or when a sourced Australian reference value is wanted. It searches the personal library first, then FSANZ. Use `sources` to limit the search to `library` or `fsanz`. Pass a matching `foodId` as `referenceFoodId` to `log_meal`.
3. **Send full detail** to `log_meal`: `breakdown` (per item: `item`, `portion`, `grams`, `calories`, `protein`, `carbs`, `fat`), `confidence` (`low`, `medium`, `high`), and total `grams`.
4. **Photos.** Estimate portions with [references/portion-estimation.md](references/portion-estimation.md), send `hasImage: true`, and tell the user which quantities are uncertain.
5. **Retries.** Generate one `requestId` (UUID) per intended entry and reuse it when retrying the same call; never generate a new one for a retry.

## Corrections and undo
- Fix an entry with `update_meal` (needs `mealId`, `date`, and the latest `version` from the write result or `get_meal`).
- Write warnings are advice; see [references/write-warnings.md](references/write-warnings.md) for every code and fix. `strict: true` rejects `placeholder_name`, `energy_mismatch`, and `possible_duplicate`.
- Call `delete_meal` only when asked; keep the `undoToken` for `restore_meal` (valid 24 hours).

## Details
- **Food library.** Set `saveToLibrary: true` when logging a packaged food from a nutrition label that the user is likely to eat again.
- **Names:** describe the contents; never use placeholders like "Balanced Meal Estimate".
- **Meal slot** (when no category is given): before 10:30 Breakfast; 10:30–14:59 Lunch; 15:00–16:59 Snacks; 17:00–21:29 Dinner; 21:30 or later Snacks
- **Energy and units:** see [references/energy-calculation.md](references/energy-calculation.md).
- **Water:** `log_water` with exactly one numeric amount, `add` (relative delta) or `setTotal` (absolute daily total), and `unit` (`glass` = 250 ml, `ml`, `l`, `oz`). The NHMRC fluid Adequate Intake for adults is about 2.1 L/day for women and 2.6 L/day for men (fluids, not total water).
