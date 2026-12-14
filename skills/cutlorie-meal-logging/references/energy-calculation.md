# Energy calculation and units

`carbs` means **available carbohydrate in grams, excluding fibre**, as on Australian (FSANZ) labels.

Calories ≈ 4 × protein(g) + 4 × available carbs(g) + 9 × fat(g) + 2 × fibre(g) + 7 × alcohol(g) + 2.4 × polyols(g)

- For a US label, pass `carbsTotal` and `fibre` in grams and omit `carbs`. The server computes `carbs = max(0, carbsTotal - fibre)`. This also applies to breakdown items.
- When fibre is unavailable, the server stores the total as `carbs` and reports `carbs_total_missing_fibre`. Correct it with `update_meal` by providing available `carbs` or by sending `carbsTotal` again with `fibre`.
- Include fibre, alcohol, and polyols (sugar alcohols) when the label lists them. They contribute to energy.
- `energyUnit: kJ` (1 kcal = 4.184 kJ) changes display only. All tool inputs stay in kcal.
