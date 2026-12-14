# Cutlorie

Cutlorie connects Claude to your Cutlorie nutrition and activity diary over the hosted Cutlorie MCP server (`https://cutlorie.com/mcp`) using OAuth 2.1 PKCE. You can log, edit, and delete meals and exercise, adjust or overwrite daily water intake, update your nutrition targets and preferences, and review daily summaries, check-ins, and weekly trends.

## What Cutlorie's tools can do

The Cutlorie MCP server exposes 24 tools across four capability groups:

- **Read (13 tools):** Read logged meals, exercise, water intake, daily/range/weekly summaries, scheduled check-ins, nutrition insights, targets and settings, your personal food library, and the FSANZ Australian Food Composition Database (AFCD):
  - `fetch`, `search`, `find_meals`, `get_checkin`, `get_context`, `get_day_summary`, `get_insights`, `get_meal`, `get_range_summary`, `get_weekly_review`, `list_exercises`, `list_meals`, `lookup_food`
- **Create and edit (8 tools):** Log, re-log, edit, and restore diary entries, and add or overwrite daily water intake:
  - `log_meal`, `relog_meal`, `update_meal` (`update_meal` overwrites the specified fields). Use `saveToLibrary: true` on `log_meal` or `update_meal` to save foods with known grams to your personal food library. These two tools also save high-confidence meals with known grams automatically when the meal has a photo or mentions a nutrition label or nutrition panel in its name or note. Library saves from `update_meal` require `write:meals` in addition to `edit:meals`.
  - `log_exercise`, `update_exercise`
  - `log_water` (`add` can be positive or negative, and `setTotal` overwrites the day's total water intake)
  - `restore_meal`, `restore_exercise`
- **Change settings (1 tool):**
  - `update_settings` updates calorie, macro, and water targets, timezone, energy display unit (`kcal` or `kJ`), and dietary preferences (diet pattern, exclusions, and goal), with `dryRun` preview support.
- **Delete (2 tools):**
  - `delete_meal` and `delete_exercise` remove a logged entry from your diary. Deletions can be reversed within 24 hours with `restore_meal` or `restore_exercise` using the single-use `undoToken` returned by the delete call, and become permanent after 24 hours.
- **Explicitly absent capabilities:** Cutlorie's tools do **not** send messages, publish content, make payments, or change account access or permissions.

## Bundled skills

This plugin bundles five Cutlorie skills that guide how Claude uses the MCP tools:

- **`cutlorie-meal-logging`**: Log meals from text, photos, or previous entries, edit/delete/restore meals, add or overwrite water intake, and save packaged foods to the personal food library.
- **`cutlorie-exercise-logging`**: Log workouts with activity calories, edit or delete logged exercises, and restore deleted exercises within 24 hours.
- **`cutlorie-budget-planning`**: Read daily budget and remaining macros, suggest fitting meals, and adjust nutrition targets via `update_settings` (with `dryRun` preview) only when asked.
- **`cutlorie-daily-checkin`**: Read-only daily nutrition check-in for scheduled or unattended runs (`get_checkin`). Does not write, update, or delete data.
- **`cutlorie-weekly-coaching`**: Read-only weekly nutrition review and coaching by default; updates nutrition targets via `update_settings` only when the user explicitly asks.

## Not medical advice

Cutlorie and its bundled skills provide general nutrition tracking, estimates, and informational coaching only. Outputs are **not professional medical advice**, diagnosis, or treatment, and do not replace clinical care. Consult a qualified doctor or dietitian for medical conditions or clinical dietary guidance.

## Data handling and privacy

Your nutrition diary data, targets, and food library entries are transmitted only between Claude and the Cutlorie MCP server at `https://cutlorie.com/mcp` over HTTPS authenticated with OAuth 2.1 PKCE. No credentials, API keys, or bearer tokens are stored in this plugin bundle.

- Privacy policy: https://cutlorie.com/privacy
- Terms of service: https://cutlorie.com/terms
- Support: https://cutlorie.com/support
- Connector docs: https://cutlorie.com/docs/connectors
