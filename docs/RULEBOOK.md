# 📕 The Rulebook — 90-Day Cloud Security + AI Red Teaming Program

Student: Prabu · Coach: Claude · Started: 2026-11-25 · 2 hrs/day
This file is law. If a session contradicts the rulebook, the rulebook wins.

---

## Rule 0 — The Legal Line (non-negotiable)

**We only ever attack systems we are explicitly allowed to attack.**

Allowed targets:
1. **Labs built to be attacked** — flaws.cloud, flaws2.cloud, PortSwigger Academy, TryHackMe, Gandalf, Crucible, CloudGoat (in our own account).
2. **Things we build ourselves** — local practice labs, our own vulnerable LLM app, our own AWS account.
3. **Explicitly permitted public targets** — e.g., `scanme.nmap.org` (the nmap project publicly permits scanning it). Permission must be written on the target's own site.
4. **Later, when skilled enough:** bug bounty programs (HackerOne/Bugcrowd) — only assets listed in a program's scope page, following its rules exactly.

**Never allowed:** any live website, API, company, or cloud account we don't own and weren't invited to test — even "just scanning", even "not exploiting anything", even "just to check reality." Unauthorized *testing* is illegal in India (IT Act §43/§66), the US (CFAA), and everywhere else — intent doesn't matter, and a security career dies instantly with one charge. The "reality check" itch gets scratched legally via Rule 0 targets #3 and #4.

---

## Rule 1 — The Learning Loop (every concept, no exceptions)

Every concept goes through 4 gates, in order:

```
THEORY  →  LAB (hands-on)  →  QUIZ  →  CHECK-OFF
```

- **Theory**: Claude teaches — analogy first, then technical, then real-life usage, then how attackers abuse it.
- **Lab**: hands-on the same day or next session. No lab = concept is NOT learned, only heard.
- **Quiz**: answered in the student's own words, no googling. Wrong answers are data, not failure — they decide what gets re-taught.
- **Check-off**: only after all three, the box in CHECKLIST.md gets ticked.

**No skipping forward.** A pending quiz blocks the next concept. (Day 1 quiz is currently pending — nothing moves until it's answered.)

## Rule 2 — Session Structure (2 hours)

| Time | Activity |
|------|----------|
| ~40 min | Theory (teaching + questions until actually clear) |
| ~65 min | Lab (hands-on; Claude gives hints first, answers only when truly stuck) |
| ~15 min | Notes in `notes/` in the student's own words + checklist update |

Every session starts with: open this folder, say **"continue my learning plan"**. Claude re-reads CHECKLIST.md and resumes at the first unchecked box.

## Rule 3 — Labs: use real ones first, build only when needed

- If a free, professional lab exists for a concept → we use it (they're better than anything we'd build in a day).
- We build a **local lab** only when no good free one exists, or when *building it is itself the lesson* (e.g., IAM policy exercises, the vulnerable LLM capstone).
- All built labs live in `labs/` as **one growing project**, not a separate webpage per concept — a page per concept gets added to the same local app. Building infrastructure must never eat the 2 hours; if a build takes more than ~30 min of lab time, Claude builds the skeleton and the student does the security-relevant parts.

## Rule 4 — No copy-paste without understanding

Any command or code run in a lab, the student must be able to explain in one sentence what it does. Claude will randomly ask "what did that flag do?" — failing twice means we slow down and re-explain. Typing speed is not the skill; understanding is.

## Rule 5 — Money

₹0 spend until the AWS detection/monitoring module needs a real account. Opening the AWS account, when it happens, starts with a billing budget + alarm before anything else. Any paid resource is an explicit decision, never a surprise.

## Rule 6 — Honesty & pace

- "I don't understand" is the most useful sentence in this program. Saying it is rewarded with a better explanation, never judgment.
- Missed days **extend** the calendar, never compress the content.
- Claude's duty: be strict, flag rushing, refuse to check boxes that weren't earned, and say plainly when an answer is wrong.

## Rule 7 — Safety hygiene for practice

- Never run exploit code copied from the internet without reading and understanding it first.
- Lab credentials/keys are always fake or lab-scoped; real credentials never go into lab files or chat.
- When we later use a real AWS account: a dedicated account used ONLY for labs, MFA on day one, tear down every lab resource at session end.

## Rule 8 — Evidence or it didn't happen

Every completed module produces something visible: notes, a working lab, or a write-up. Final 3 write-ups (Phase C) are portfolio pieces. The goal isn't finishing a checklist — it's being able to *show and explain* each skill in an interview.

---

*Amendments to this rulebook are made together, in writing, in this file.*
