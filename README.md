# Learning Kit — Cloud + AI Security (90-Day Journey)

My self-paced path from "knows security concepts, zero hands-on" to job-useful **AWS cloud security** and **AI red teaming**, at ~2 hours/day. This repo is the permanent record: what I'm learning, how the learning system was built, the daily workflow, and every day's answers with the model answers and explanations.

## What this covers

- **Month 1 — Foundations + AWS Cloud Security:** revision sprint (auth, crypto, networking, cloud model, attacks), then IAM, S3/data, networking, and detection. Proof: flaws.cloud levels 1–6.
- **Month 2 — AWS depth + AI Security foundations:** cloud attack paths, incident response, then how LLMs work and the OWASP LLM Top 10. Proof: Gandalf + PortSwigger LLM labs.
- **Month 3 — AI Red Teaming + Capstone:** garak/PyRIT, then build-attack-defend a vulnerable LLM app. Proof: 3 write-ups published here.

Full plan: [`curriculum/syllabus.json`](curriculum/syllabus.json) · lesson content for week 1: [`curriculum/week-01.json`](curriculum/week-01.json)

## How it works

Two pieces work together:
1. **The Learning Desk dashboard** (a private claude.ai artifact) — my nightly driver: each session runs Learn → Lab → Explain-back → Quiz → Notes, tracks streaks, times quizzes, and runs weekly exams with spaced repetition.
2. **Claude (this chat)** — my teacher: explains concepts, builds custom labs (like CloudVault), grades answers, and authors each week's content into the dashboard.

How the whole system was built, and a prompt to rebuild it: [`docs/BUILD-STORY.md`](docs/BUILD-STORY.md)
The daily/weekly flow and the rules: [`docs/WORKFLOW.md`](docs/WORKFLOW.md) · [`docs/RULEBOOK.md`](docs/RULEBOOK.md)

## Repo map

| Folder | What's in it |
|--------|--------------|
| `docs/` | Build story, workflow, rulebook, master checklist |
| `curriculum/` | The plan (syllabus) and lesson content (per week) |
| `labs/` | Hands-on labs I build and run (e.g. CloudVault) |
| `daily-logs/` | One file per lesson finished: concepts, my answers, model answers, explanations |
| `notes/` | Note template |

## Progress

- ✅ **R1 — Authentication, Authorization & Auditing** (theory + CloudVault lab + quiz)
- 🔄 **R2 — Encryption & Hashing** (quiz 58% → rework **passed 90%**; finishing Notes)
- ⬜ R3 Networking → R4 Cloud model → R5 Attacks → then AWS weeks

## The one rule that matters

**Rule 0:** only ever attack systems I'm explicitly allowed to — labs built to be attacked, things I build myself, and explicitly permitted targets. Never any live site I don't own. Details in [`docs/RULEBOOK.md`](docs/RULEBOOK.md).
