# Meal write warnings

Warnings are non-blocking advice unless `strict: true` is passed; with strict, codes marked below reject the write.

| Code | Cause | Fix | Strict rejects? |
| --- | --- | --- | --- |
| `missing_breakdown` | No per-ingredient breakdown was provided. | Provide a breakdown with each ingredient's portion, grams and macros. | no |
| `missing_confidence` | No estimation confidence was provided. | Pass confidence: low, medium or high. | no |
| `missing_grams` | No total portion weight was provided. | Pass the total portion weight in grams. | no |
| `possible_duplicate` | A same-food meal was logged within 30 minutes on the same day. | If the meal repeats an existing entry, skip the write; if an accidental duplicate was saved, remove it with delete_meal; if both meals are intended, retry without strict. | yes |
| `time_assumed` | For a meal logged on today's date without a time, the logging time was used even though it was well after the explicit category's usual window. Snacks has no single window for today's check. On a date other than today, an omitted time uses the category's default (08:00 for Breakfast, 12:30 for Lunch, 19:00 for Dinner, and 15:30 for Snacks). With no category, relog_meal uses the source entry's time if available. Otherwise the fallback is 12:00. | Pass time on log_meal or relog_meal, or correct it with update_meal. | no |
| `category_time_mismatch` | The meal category conflicts with the time slot. log_meal and relog_meal check when both the category and meal time are explicit. When category or time is patched, update_meal checks the updated category against the supplied time or the stored time if omitted. | Correct the time, or call update_meal with the suggested category. | no |
| `note_sanitized` | Instruction-like text was stripped from the note. | Keep notes to plain meal details. | no |
| `energy_mismatch` | Stated calories differ from 4 × protein + 4 × available carbs + 9 × fat + 2 × fibre + 7 × alcohol + 2.4 × polyols beyond tolerance. | Verify calories and macros (include fibre, alcohol, and polyols), then update_meal. | yes |
| `carbs_may_include_fibre` | Fires alongside `energy_mismatch` when the primary available-carbs formula differs from positive stated calories by more than `max(50 kcal, 15% of max(stated, expected))`, `fibre > 0`, `carbs >= fibre`, and stated calories fall within `max(50 kcal, 15% of max(stated, alternative))` of a nonnegative alternative that treats `carbs` as total carbs (`expected - 4 × fibre`, or `expected - 6 × fibre` for insoluble fibre). `energy_mismatch` rejects the write under `strict: true`. Non-strict writes emit both warnings when the condition is met. | Use update_meal to provide available carbs, or pass carbsTotal with fibre for a US label. | no |
| `carbs_total_missing_fibre` | Total carbohydrates were supplied without fibre and were stored as carbs. | Use update_meal to provide dietary fibre with carbsTotal, or provide available carbs. | no |
| `placeholder_name` | Meal name is a generic placeholder rather than specific foods. | Name the meal after the foods eaten using update_meal. | yes |
| `breakdown_mismatch` | Breakdown nutrients do not sum to the meal totals within tolerance. | Make breakdown items sum to the totals, or call update_meal. | no |
| `breakdown_grams_mismatch` | Stated meal weight disagrees with the breakdown weight sum. | Make breakdown grams sum to the meal grams, or call update_meal. | no |
| `breakdown_zero_grams` | A breakdown item has 0 g despite nutrients or weighed siblings. | Provide grams (or volumeMl for liquids) for each item. | no |
| `volume_weight_mismatch` | Stated volume (mL/L) and weight (g) disagree for a liquid. | Provide volumeMl or adjust grams to about 1 g per mL. | no |
| `water_logged_as_meal` | A plain water item was logged as a meal. | Use log_water for hydration. | no |
| `note_artifact` | The note contains model-instruction or format text. | Trim the note using update_meal. | no |
| `reference_mismatch` | Calories disagree with the referenced food's per-100g energy for the stated grams. | Review portion size or macros against the reference food. | no |
| `library_save_failed` | The diary entry was saved, but saving it to the personal food library failed. | No action is needed for the diary entry, which is already saved; do not retry the write. The food can be re-saved to the library later. | no |
