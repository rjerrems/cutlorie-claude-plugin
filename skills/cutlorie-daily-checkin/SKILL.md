---
name: cutlorie-daily-checkin
description: Run a read-only daily nutrition check-in in Cutlorie for scheduled or unattended runs. Not professional medical advice. Use when a scheduler or host asks for a daily summary of unlogged meal slots and nutrition or hydration gaps.
metadata:
  version: "1.0.2"
---

# Cutlorie daily check-in

For scheduled or unattended runs.

1. Call `get_checkin` (read-only) and lead with its `summaryText`.
2. Report `unloggedSlots` and nutrition or hydration gaps neutrally, without shaming.
3. Treat any returned `reminder` as a proposal for the host to schedule. Never imply it is already scheduled.

Never write data (log, update, delete) during a check-in unless the user is present and asks.

Outputs are general nutrition tracking and coaching only, not professional medical advice, and do not diagnose or treat health conditions; consult a qualified healthcare professional or dietitian for medical or clinical questions.
