# How this learning system was built

This file records what the system is, how it came together, and a prompt you can reuse to rebuild the same thing from scratch.

## The idea

Go from "knows security concepts, zero hands-on" to job-useful **AWS cloud security + AI red teaming** in 90 days at ~2 hours/day. The learner (already certified in security fundamentals ~1 year ago, English as a second language) wanted:

- Theory taught like a teacher: **analogy first → technical → where it's used in real life → how attackers abuse it**, simple enough to remember "even after a decade."
- **Hands-on for every concept** — build a lab/webpage per concept if needed.
- A **rulebook** for how the process runs, and a **complete checklist** to track every task.
- Free/no-account labs first; defer paid AWS billing until actually needed.
- Strict, useful sessions. Only ever attack things that are legal to attack.

## The two pieces

1. **The Learning Desk dashboard** — a private claude.ai artifact (single-file HTML app with its own owner-only database). It's the nightly driver:
   - Each lesson runs 5 steps: **Learn → Lab → Explain-back → Quiz → Notes.**
   - Quiz **passes at core ≥ 85%.** Below that, it opens a **rework**: re-teach + a 5-question retest.
   - It tracks streak/attendance, times quizzes, and schedules **spaced-repetition reviews** after each pass.
   - Data model (collections): `curriculum/syllabus`, `curriculum/week-NN`, `progress/state`, `sessions/<dayKey>`, `topics/<key>`.
2. **Claude (the chat)** — the teacher and content author:
   - Explains concepts, builds custom labs (e.g. the CloudVault app), and grades written answers with feedback.
   - Authors each week's lesson/quiz content into the dashboard's `curriculum/week-NN` document.
   - Keeps the checklist and the learner's memory in sync.

> The dashboard was adapted from the learner's own "Study Desk" app. A **separate copy** ("Learning Desk") was published so the original is never modified. All curriculum content lives in the copy's database.

## How the curriculum is structured

- `curriculum/syllabus` — 3 months, weekly topics, per-day `key / topic / objectives / keyConcepts`. (Mirrored in [`../curriculum/syllabus.json`](../curriculum/syllabus.json).)
- `curriculum/week-NN` — the actual teaching content for each day:
  - `lesson[]` — `{h, body}` sections (the analogy-first explanations)
  - `microChecks[]` — quick MCQs with `why`
  - `lab{}` — mission + ordered steps (guided/hint/challenge; some `verify:true`)
  - `core[]` / stretch — the quiz bank with `concept`, `q`, model `a`
  - `source` — an authoritative reference link

The machine-readable week content lives in the dashboard DB. To export it for this repo: read `curriculum/week-NN` from the Learning Desk database and save it under `curriculum/`. The human-readable version of each day is written up in [`../daily-logs/`](../daily-logs/).

## A prompt to rebuild the same system

> Act as my security teacher and hands-on lab guide for a 90-day program (2 hrs/day) taking me from "knows concepts, zero hands-on" to job-useful **AWS cloud security + AI red teaming**. I'm already certified in security fundamentals, so compress that into a 5-day revision sprint first.
>
> Teach every concept in this order: **analogy first, then the technical explanation, then where it's used in real life, then how attackers abuse it** — simple and memorable, plain English.
>
> For each concept I want real hands-on. Use free, no-account labs first and defer any paid cloud account until it's actually required. Build a small self-contained lab (a local webpage is fine) when a concept needs one.
>
> Enforce one hard rule: I only ever attack labs built to be attacked, things I build myself, or explicitly permitted targets (e.g. scanme.nmap.org). Never any live site I don't own.
>
> Run each lesson as 5 steps — Learn, Lab, Explain-back (I explain it in my own words), Quiz, Notes. The quiz passes at 85%; below that, re-teach me and give a 5-question retest. Track progress on a **day-by-day (day-N) basis, not by calendar weekday**, so skipping or doubling up never breaks the schedule. Keep a rulebook, a master checklist, and record each finished day with my answers, the model answers, and the explanations.

See [`WORKFLOW.md`](WORKFLOW.md) for the exact daily/weekly flow and [`RULEBOOK.md`](RULEBOOK.md) for the rules.
