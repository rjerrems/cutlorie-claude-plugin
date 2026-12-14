---
name: cutlorie-exercise-logging
description: Log workouts, walks, runs, and other exercise with activity calories in Cutlorie. Edit or delete logged exercises, or restore deleted exercises within 24 hours. Use when the user reports a workout or asks to correct, delete, or restore a logged exercise.
metadata:
  version: "1.1.2"
---

# Cutlorie exercise logging

## Avoid double counting
Call `list_exercises` for the date first. MCP excludes all workouts imported from Apple Health. If the workout may have synced from Apple Health, ask the user to confirm whether it is already in Cutlorie before logging it.

## Logging
- Call `log_exercise` with `name`, `caloriesBurned` (active kcal; use a conservative estimate), and `date`/`time`.
- Generate one `requestId` per intended entry and reuse it on retries.
- Tell the user the burn is an estimate.
- When relevant, explain that `budget = target + activityCredit`, where the user's budget policy determines how much activity credit applies (zero under a fixed budget, so logged exercise may not change the budget).

## Corrections
- Fix an entry with `update_exercise` (`exerciseId`, `date`, `version` from `list_exercises`, `caloriesBurned`).
- Call `delete_exercise` only when the user asks. Keep the returned `undoToken` and call `restore_exercise` to undo the deletion within 24 hours.
