# Workflow — how a day and a week run

## The schedule model: day-N, not weekday

Progress is counted by **days completed (Day 1, Day 2, Day 3 …), not by calendar weekday.**

Why this matters: an earlier design keyed the integration lab to actual Saturdays and the weekly exam to actual Sundays, and counted the streak on weekdays only. That breaks the moment you skip a day or want to do the next lesson early — the lab/exam become unreachable except on one calendar day. The day-N model fixes that:

- You advance by **finishing a lesson**, whenever you sit down — not by what day of the week it is.
- A "week" is just a block of 5 lessons + 1 integration lab + 1 review/exam. You reach the lab when the 5 lessons are done, and the exam when the lab is done — **by completion, regardless of the date.**
- Skipping a day costs you nothing but time. Doubling up (two lessons in one sitting) is fine.
- The streak counts **any day you study**, not weekdays.

> Status: the repo and plan use the day-N model. The dashboard app is being updated to match (its original build was weekday-driven).

## One lesson = 5 steps

Each day's lesson runs the same loop. Don't skip steps.

1. **Learn** — read the lesson (analogy → technical → real-world → attacker's view).
2. **Lab** — do the hands-on. Guided steps build up to a `challenge` you complete and (where marked) verify.
3. **Explain-back** — explain the concept in your own words. This is where misconceptions surface.
4. **Quiz** — core + stretch questions. **Pass = core ≥ 85%.**
   - Below 85% → **rework**: the teacher re-teaches the weak spots, then a 5-question retest.
5. **Notes** — write what you fixed, what still confuses you, and tomorrow's first task. Finishing Notes closes the day.

Passing a day schedules **spaced-repetition reviews** so earlier concepts come back before you forget them.

## A week (block of 7 lesson-units)

- **5 concept lessons** (the 5-step loop each).
- **1 integration lab** — pull the week together in one sitting (e.g. attack CloudVault fully + run an nmap scan + write it up).
- **1 review/exam** — a mixed retest across the week, plus the write-up that becomes a portfolio note.

All reached by completion, in order — not by calendar day.

## Where everything is recorded

- **Dashboard (Learning Desk artifact):** live progress, quiz scores, timings, spaced-repetition schedule. Source of truth for *state*.
- **This repo:**
  - `daily-logs/` — one file per finished day: concepts, my answers, model answers, explanations. Written up after each day closes.
  - `docs/CHECKLIST.md` — the master task list; tick Theory / Lab / Quiz per concept.
  - `curriculum/` — the plan and lesson content.
  - `labs/` — the hands-on labs themselves.
- **Memory (local, this device only):** the plan's shape and decisions, so sessions stay consistent.

## The golden rule

Before any lab, re-read [`RULEBOOK.md`](RULEBOOK.md) **Rule 0**: attack only labs built to be attacked, things you build yourself, or explicitly permitted targets. Never a live site you don't own — not even "just scanning."
