---
name: get-started
description: How to work with a gym's Limberjack account. Use when the user asks about their gym's workouts, programming, cycles, weekly plan, fatigue or scores, or wants a workout priced, drafted, scheduled or moved in Limberjack.
---

# Working in Limberjack

Limberjack holds one gym's workout programming. The connected account is bound to a single gym, chosen when the user signed in. Every tool reads or writes that gym only.

## Read before you write

- Start with the week: `get_weekly_plan` and `get_daily_plan` show what the programmer planned for each day. A day's planned blocks are the brief. Write to them.
- Both also give `class_lengths`: how long the class is and how many minutes go to the gathering, the warmup, the reset between workouts, the practice before a later workout and the Cooldown. What is left is the time the workouts have. `list_session_templates` lists the day templates a programmer can put on a day.
- `list_workouts`, `search_workouts` and `get_workout` show what the gym already has. `list_cycles` and `get_cycle` show the training cycles.
- `get_muscle_fatigue` and `get_balance_report` show what a week is doing to the class. Pass `include_drafts` when the days you read have pending drafts.

## Writing a workout

1. Call `get_workout_syntax` once. Workouts are written as text in Limberjack's own syntax.
2. Use movements the gym already has (`list_elements`), with the loads, reps and distances it actually programs.
3. To check an idea without saving anything, use `calculate_intensity`.
4. To save, use `create_draft_workout`. It always creates a draft that waits for the programmer's approval in Limberjack. Read the warnings it returns and fix what they name.

To plan a whole week, use `plan_week` to see a proposal, then pass its `proposal_id` to `accept_week_plan` to write its drafts. Never build a week one occurrence at a time.

## Changing the schedule

- Preview first with `dry_run_schedule`. It saves nothing.
- To make several changes, send the previewed list to `apply_changes`. It saves all of them or none.
- Move a scheduled session with `move_workout` and a draft with `move_draft`. Do not unschedule and reschedule to change a date.
- Say what you are about to change and get the user's go-ahead before any tool that writes.

## Notes

A workout's coach and athlete notes describe the workout itself and travel with it. Anything about one day or one week belongs in the occurrence notes. When you state a finishing time, use the class's time from the tool's `note_context`, never the time cap.

## When something fails

- An authorization error means the user's role at the gym does not allow that action, or the subscription has lapsed. Say so plainly and point them to their gym's page in Limberjack.
- A rate-limit error means wait before trying again. Do not retry in a loop.
