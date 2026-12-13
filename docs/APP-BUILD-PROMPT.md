# App build prompt — "Cloud + AI Security Learning Desk"

This whole file is one prompt. **Copy everything below the line into Gemini** (or any capable coding model). It asks for a complete, runnable application that implements my 90-day Cloud + AI Security learning process end to end, with my current progress preloaded.

> Note on scope: the prompt builds the full app and embeds **Week 1** as real, finished content. It then tells the model to generate Weeks 2–13 content in the same schema from the syllabus. If a single response truncates, the prompt tells the model how to continue in follow-ups without breaking the app.

---

====================  COPY FROM HERE  ====================

# ROLE

You are a senior full-stack engineer and instructional-design engineer. Build me a **complete, runnable, self-contained web application** called **"Learning Desk — Cloud + AI Security"**. It must run with **no backend and no sign-in**: all data lives in the browser (IndexedDB, with a localStorage fallback). Output the full project so I can run it immediately.

Do not ask me questions first. Build it using the spec below. If any response is cut off by length, stop at a file boundary and continue in the next message with the marker `>>> CONTINUE <file path>`; never leave a file half-written in a way that breaks the build.

# 1. WHAT THIS APP IS

A personal, self-paced learning cockpit that takes one learner from "knows security concepts, zero hands-on" to job-useful **AWS Cloud Security + AI Red Teaming** over a 90-day plan at ~2 hours/day. It is both a **teacher** (shows lessons, labs, quizzes, model answers, explanations) and a **tracker** (progress, streak, notes, spaced repetition).

The learner is already certified in security fundamentals (~1 year ago) and English is their second language. Keep all UI copy plain and simple.

# 2. TECH STACK (use exactly this unless impossible)

- **React + Vite + TypeScript**, **Tailwind CSS** for styling.
- **IndexedDB** via a tiny wrapper (e.g. `idb`), with a localStorage fallback. No server, no auth.
- Routing with `react-router`.
- State: React context + hooks (no heavy state lib needed).
- All content (curriculum) shipped as **seed JSON** bundled in the app and loaded into IndexedDB on first run; the app is fully usable offline.
- Provide `package.json`, `vite.config.ts`, `index.html`, `tailwind.config.js`, and all `src/` files. Include a `README.md` with `npm install` / `npm run dev`.
- Must build clean with no TypeScript errors.

# 3. THE SCHEDULING MODEL — DAY-N, NOT WEEKDAY (critical)

Progress is counted by **days completed (Day 1, Day 2, Day 3 …), never by calendar weekday.** This is a hard requirement — do not tie anything to Saturday/Sunday or Mon–Fri.

- The learner advances by **finishing a lesson**, whenever they sit down.
- A "week" is a block of **5 lessons + 1 integration lab + 1 review/exam**.
- Unlock rules (by completion only):
  - The week's **integration lab** unlocks when all 5 of that week's lessons are `done`.
  - The week's **review/exam** unlocks when the integration lab is `done`.
  - The **next week's first lesson** unlocks when the exam is `passed`.
- Skipping a calendar day costs nothing. Doing two lessons in one sitting is allowed.
- **Streak** = number of consecutive **calendar days (learner's local date)** on which at least one step was completed. A gap of a day resets the streak; it is NOT weekday-based and weekends count.
- The Home screen always shows the single **next action** = the first not-`done` unit in order, respecting the unlock rules above.

# 4. THE LESSON FLOW — 5 STEPS

Each day's lesson is a stepper with 5 steps; steps unlock in order:

1. **Learn** — render the lesson sections (`lesson[]`, each `{h, body}`). Support simple inline markers in `body`: `!tip ...` → tip callout, `!sec ...` → security/attacker callout. Also render `microChecks[]` (quick MCQs with instant feedback showing `why`).
2. **Lab** — render the lab mission and ordered `steps[]`. Step levels: `guided`, `hint`, `challenge`. Steps with `verify:true` require the learner to paste their result/answer before continuing. Show `command`, `expected`, `purpose`, `meaning`, and (if present) `parts`, `aws`, `work`, `hint`.
3. **Explain-back** — a free-text box: the learner explains the concept in their own words. Save it. (Grading of this is optional, see §6.)
4. **Quiz** — present the day's `core[]` and stretch questions. Core short-answer questions are free-text; stretch may include MCQ. **Pass = core score ≥ 85%.** On submit, grade (see §6), then always reveal each question's **model answer** and the learner's answer side by side.
   - If core < 85% → open a **Rework**: show a short re-teach for the weak concepts, then a **5-question retest**. Passing the retest (≥ 85%) clears the day.
5. **Notes** — a short journal: "What I fixed", "What still confuses me", "Tomorrow's first task". Finishing Notes marks the day `done`.

On marking a day `done`, schedule **spaced-repetition reviews** for its key concepts at +1 day, +3 days, +7 days, +16 days (store as review items with due dates; surface due reviews on Home).

# 5. DATA MODEL

```ts
Course { id, title, months: Month[] }
Month { n, title, goal, external }           // external = the proof/milestone
Week  { w, month, title, days: Day[], integrationLab: Lab, exam: QuizBank }
Day   {
  key, topic, objectives: string[], keyConcepts: string[],
  lesson: { h: string, body: string }[],
  microChecks: { q, o: string[], a: number, why }[],
  lab: Lab,
  core: QA[],            // quiz bank, short-answer
  stretch: QAorMCQ[],    // scenario / mcq
  source: { title, url }
}
Lab   { mission, where?, steps: LabStep[] }
LabStep { title, level:'guided'|'hint'|'challenge', purpose?, command?, expected?, meaning?, parts?, aws?, work?, hint?, verify?:boolean, task? }
QA    { concept, q, a }                       // a = model answer
MCQ   { q, o: string[], a: number, why }

Progress {
  dayKey,
  status: 'locked'|'learning'|'lab'|'explain'|'quiz'|'rework'|'done',
  learnDone, labAnswers, explainText,
  quiz: { answers, grades, result: { core, stretch, total, pass } },
  rework?: { answers, grades, result: { core, pass } },
  notes: { fixed, confuses, tomorrow },
  completedAt?
}
AppState { streak, lastActiveDate, reviews: { concept, dayKey, dueDate, doneDate? }[] }
```

Persist everything in IndexedDB. Provide **Export** (download whole state as JSON) and **Import** (restore from JSON) in Settings — this is the backup mechanism.

# 6. GRADING (two modes)

Grading must work with zero setup, and be better if an API key is provided:

- **Default — self-grade against model answer:** on quiz submit, reveal the model answer for each question and let the learner mark each core answer Correct / Partial / Wrong. Core score = (correct = 1, partial = 0.5, wrong = 0) averaged. This needs no network.
- **Optional — AI grading (Gemini):** in Settings, let the learner paste a **Gemini API key** (stored locally only). If present, grade each core answer by calling the Gemini API with: the question, the model answer, and the learner's answer; return `{result: 'correct'|'partial'|'wrong', feedback}`. Show the feedback. If the call fails, fall back to self-grade. Never hardcode a key.

Pass threshold is **core ≥ 0.85** everywhere (first quiz and rework retest).

# 7. SCREENS

- **Home / Today:** big "Next action" card (day-N), current streak, overall progress bar (days done / total), any spaced-repetition reviews due today, and a jump-in button.
- **Lesson:** the 5-step stepper (§4).
- **Rework:** re-teach cards + 5-question retest.
- **Plan / Map:** all months → weeks → days, with each day's status; shows locks and the day-N flow (lessons → integration lab → exam). No calendar weekdays.
- **Labs:** list of hands-on labs; embed the **CloudVault** lab (see §9) as a route that renders the provided standalone HTML in an iframe/sandbox; link external labs (flaws.cloud, PortSwigger, TryHackMe, scanme.nmap.org) with the Rule 0 reminder.
- **Rulebook:** render the rules in §8.
- **Journal:** all saved notes and explain-backs, newest first.
- **Settings:** export/import backup JSON, optional Gemini API key, reset progress (with confirm).

Design: clean, calm, dark-mode friendly, mobile-usable. One accent color. Big readable type. Callouts for `!tip` (blue) and `!sec` (red/amber).

# 8. THE RULEBOOK (render verbatim on the Rulebook screen)

- **Rule 0 — Legal line (most important):** Only ever attack systems you are explicitly allowed to: labs built to be attacked, apps you build yourself, or targets that publicly permit it (e.g. `scanme.nmap.org`). Never a live site you don't own — not even "just scanning."
- **Rule 1 — The loop:** Every concept runs Learn → Lab → Explain-back → Quiz → Notes. No skipping steps.
- **Rule 2 — The session:** ~2 hours: ~40 min learn, ~65 min hands-on, ~15 min quiz + notes.
- **Rule 3 — No copy-paste without understanding:** never run a command you can't explain in one line.
- **Rule 4 — Spend nothing until needed:** use free/no-account labs first; defer paid cloud accounts.
- **Rule 5 — Honesty & pace:** mark a concept done only when you can explain it and did the lab. Day-N, not calendar — a skipped day is fine, just continue.
- **Rule 6 — Safety hygiene:** keep keys/secrets out of code and screenshots; use throwaway creds in labs.
- **Rule 7 — Pass bar:** a quiz passes at core ≥ 85%; below that, re-learn and retest.
- **Rule 8 — Evidence:** every finished week produces a short write-up (portfolio note).

# 9. THE FIRST LAB — CLOUDVAULT (include as a bundled file)

Ship a file `public/labs/cloudvault.html`: a **self-contained, offline, deliberately-vulnerable browser app** teaching authentication vs authorization, with three intentional flaws and four missions:
- A login page (`CloudVault`). A user `alice` whose password is **leaked in the page source** (mission 1 = find it; this is an *authentication* failure — a leaked credential).
- An **unsigned session token** the user can tamper with to change role `user`→`admin` (mission 2 = privilege via broken access control).
- A document-open endpoint with **no authorization check**, so the admin-only doc opens directly (mission 3 = missing authz check). Both 2 and 3 are *authorization* failures.
- Mission 4 = explain in one line which gate each bug attacks.
- A capture flag like `FLAG{authz_broken_you_read_admin_data}` shown when the admin doc is read.
Keep it a single HTML file with inline CSS/JS, no network calls, runs by opening the file. Clearly comment that it is an intentionally-insecure teaching lab.

# 10. CURRICULUM — SEED DATA

Seed the app with this plan. **Week 1 is given in full below — use it verbatim as the content and as the schema template.** For Weeks 2–13, the syllabus-level definition is given; you must **author the full `lesson[]`, `microChecks[]`, `lab{}`, `core[]`, `stretch[]`, and `source` for each of those days in the same shape and teaching style as Week 1** (teaching style in §11). Keep labs Rule-0 safe (own-built or explicitly-permitted targets only).

## Months (milestones)
1. **Foundations + AWS Cloud Security** — goal: revise security basics, then hands-on AWS IAM, S3, networking, detection. External proof: flaws.cloud levels 1–6.
2. **AWS Security Depth + AI Security Foundations** — goal: cloud attack paths & incident response, then how LLM systems work and break. External proof: Gandalf + PortSwigger LLM labs.
3. **AI Red Teaming + Capstone** — goal: automated AI red-teaming tools, then build-attack-defend a vulnerable LLM app. External proof: 3 write-ups published on GitHub.

## Syllabus (weeks and days)
- **Week 1 — Revision Sprint** (integration lab: "Auth + Crypto Integration Lab"): r1-auth, r2-crypto, r3-net, r4-cloud, r5-attacks. *(full content below)*
- **Week 2 — AWS IAM Deep Dive** (Sat: Build and break IAM policies):
  - a-iam-1 AWS Orientation & Core Services — concepts: EC2, S3, VPC, Lambda, IAM.
  - a-iam-2 IAM Users, Groups and Roles — user vs group vs role, access key.
  - a-iam-3 IAM Policy JSON — policy, statement, effect, action, resource; read a policy, predict allow/deny.
  - a-iam-4 Policy Evaluation Logic — explicit deny, implicit deny, allow; explicit-deny-wins.
  - a-iam-5 Least Privilege in Practice — least privilege, wildcard, scoping; tighten an over-permissive policy.
- **Week 3 — S3, Data & Network Security** (Sat: flaws.cloud levels 1–3):
  - a-s3-1 S3 Buckets and Access — bucket policy, ACL, public access block.
  - a-s3-2 Encryption with KMS — KMS, envelope encryption, key rotation.
  - a-net-1 VPC and Subnets — VPC, subnet, route table, internet gateway; public vs private subnets.
  - a-net-2 Security Groups vs NACLs — security group, NACL, stateful vs stateless.
  - a-secrets Secrets & Key Management — Secrets Manager, hardcoded secret, rotation.
- **Week 4 — Detection & Monitoring** (Sat: flaws2.cloud defender track):
  - a-det-1 CloudTrail — API call, audit log.
  - a-det-2 GuardDuty & Config — threat detection vs configuration tracking, finding.
  - a-det-3 CloudWatch & Alarms — metric, alarm.
  - a-det-4 Security Hub — standard, aggregation.
  - a-det-5 Reading Logs in an Investigation — timeline, source IP, principal; trace an attacker through logs.
- **Weeks 5–8 (Month 2):** author days covering, in order: (5) AWS attack paths & privilege escalation (CloudGoat-style, own account), (6) Incident response in the cloud (containment, CloudTrail forensics), (7) How LLMs & prompts work + the OWASP LLM Top 10, (8) Prompt injection & jailbreaks (practice on Gandalf by Lakera and PortSwigger LLM labs — permitted targets). 5 days each + integration lab + exam, same schema.
- **Weeks 9–13 (Month 3):** author days covering, in order: (9) MITRE ATLAS & AI threat modeling, (10) Automated AI red-teaming with garak, (11) Red-teaming with PyRIT, (12) Build a deliberately-vulnerable LLM app (own-built), (13) Capstone: attack then defend that app + write up 3 findings. Same schema; all labs own-built or explicitly permitted.

## WEEK 1 — FULL CONTENT (use verbatim)

Use this exact content for Week 1's five days. (Format: each day has lesson[], microChecks[], lab, core[], stretch[], source.)

### Day r1-auth — Authentication, Authorization & Auditing
- objectives: tell authN/authZ/auditing apart; explain MFA, sessions, least privilege; spot which fails in a breach.
- keyConcepts: authentication, authorization, auditing, MFA, least privilege, session token.
- lesson:
  - "The airport in your head": Passport check = **authentication** (who are you?). Boarding-pass check = **authorization** (what may you do?). CCTV = **auditing** (what did you do?). You can be authenticated and still not authorized.
  - "How each one works": authN uses factors — know (password), have (phone code), are (fingerprint); two together = MFA. After login you get a **session token** so you don't retype your password. authZ checks identity against permissions each action; safest rule is **least privilege**. `!sec` Most cloud breaches are authorization mistakes (an open bucket, an over-powerful account) — the door was left unlocked, nobody picked the lock.
  - "Where this is in AWS": **IAM** does authN + authZ; **IAM policies** (JSON) authorize every action; **CloudTrail** is the auditing camera recording every API call.
- microChecks: (1) "A hacker logs in with your stolen password. Which gate did they defeat?" options [Authentication, Authorization, Auditing] answer=Authentication, why "They proved a false identity." (2) "What does least privilege mean?" options [give admin to everyone, give the minimum access needed and no more, turn off logging] answer=2nd, why "limits damage when an account is misused."
- lab (CloudVault): mission "watch authentication and authorization fail as two separate things." Steps: open `labs/cloudvault.html` (guided); break authentication — find alice's leaked password, capture flag, say why it's an authN failure (challenge, verify); break authorization — read the admin doc two ways (edit session token role→admin; open the document endpoint directly), say why both are authZ failures (challenge, verify).
- core quiz (q → model answer):
  - authN vs authZ in one sentence → "Authentication proves who you are; authorization decides what you are allowed to do."
  - MFA and why stronger → "MFA requires two or more different factors, so a stolen password alone isn't enough."
  - why least privilege → "It limits damage if an account is stolen; it can only do the minimum it was given."
  - "A bucket is readable by the whole internet — authN or authZ failure?" → "Authorization: no identity was faked; the rules allowed everyone to read."
  - what is a session token → "A temporary proof of identity issued after login so you don't re-enter your password each action."
  - which AWS service does authN+authZ, which records auditing → "IAM handles authN+authZ; CloudTrail records actions."
  - why most cloud breaches are authZ not broken crypto → "Attackers abuse over-permissive/misconfigured access rather than breaking crypto."
  - one example each of know/have/are → "Know: a password. Have: a phone code. Are: a fingerprint."
- source: OWASP Broken Access Control — https://owasp.org/www-community/Broken_Access_Control

### Day r2-crypto — Encryption & Hashing
- objectives: symmetric vs asymmetric; why TLS uses both; why passwords are hashed not encrypted.
- keyConcepts: symmetric, asymmetric, TLS handshake, hashing, encryption at rest, encryption in transit, key management.
- lesson:
  - "Two kinds of locked box": **Symmetric** = one key locks/unlocks, fast (AES), problem is sharing the key. **Asymmetric** = public key locks, private key unlocks; solves key sharing but slow. `!tip` Symmetric = one key for the box; asymmetric = a public mail slot anyone posts into, a private door only you open.
  - "Why TLS uses both": handshake uses **asymmetric** to agree a shared key, then switches to fast **symmetric** for the data. Asymmetric for the introduction, symmetric for the conversation.
  - "Hashing is a blender": a hash is a one-way fingerprint, cannot be reversed; sites store the hash, not the password; at login they hash your input and compare. `!sec` If a site can email you your real password, they stored plaintext. Encryption **at rest** protects stored data (KMS); **in transit** protects moving data (TLS); a review checks both.
- microChecks: (1) "Why does TLS use symmetric for the actual data?" → "It is much faster than asymmetric." (2) "A site emails you your real old password — what does this prove?" → "They stored it in plaintext."
- lab: mission "see the padlock's certificate and reason about at-rest vs in-transit." Steps: inspect a real TLS certificate (open any https site, padlock → certificate details) (hint); classify at-rest vs in-transit for 3 apps you use, paste a table (challenge, verify).
- core quiz (q → model answer):
  - symmetric vs asymmetric → "Symmetric uses one shared key; asymmetric uses a public key to lock and a private key to unlock."
  - why TLS uses both → "Asymmetric safely sets up a shared key during the handshake; symmetric then encrypts the data quickly."
  - what asymmetric solves that symmetric can't → "Safely sharing a key without a spy copying it in transit."
  - hashing vs encryption → "Encryption is reversible with a key; hashing is one-way."
  - why store a hash not the password → "If the database leaks, attackers get fingerprints they cannot reverse."
  - what if a site can email your real password → "They stored it in plaintext, which is unsafe."
  - one example each at rest / in transit → "At rest: files encrypted on disk with KMS. In transit: a page loaded over TLS/HTTPS."
  - why attackers rarely break the encryption itself → "Modern crypto is effectively unbreakable, so they steal keys or find unencrypted copies; the weak point is key management and configuration."
- stretch: MCQ "DB stolen — why better if hashed not encrypted?" → "A hash cannot be reversed, so there is no key that can unlock all passwords." Scenario "bank https handshake, why not asymmetric for the whole session?" → model answer: server sends cert + public key, browser verifies it's the real bank, they agree a shared key via asymmetric, then switch to symmetric for the data because asymmetric is too slow for the whole session.
- source: Cloudflare — What is TLS? — https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/

### Day r3-net — Networking for Security
- objectives: IP/ports/TCP vs UDP/DNS; what a firewall does; read a port scan.
- keyConcepts: IP address, port, TCP, UDP, DNS, firewall, NAT.
- lesson:
  - "Addresses, doors and the phonebook": IP = street address; **port** = a numbered door (web 80/443, SSH 22); **DNS** = phonebook turning a name into an IP. `!tip` A **port scan** is knocking on every door to see which answer.
  - "TCP vs UDP, and firewalls": TCP = phone call (reliable); UDP = postcard (fast, no confirmation); a **firewall** decides which ports are reachable and from where — in AWS this is a **security group**; **NAT** lets private machines share one public IP.
  - "Why this matters": `!sec` every open port is a possible way in; an unexpected open port (a database exposed to the internet) is a classic cloud mistake.
- microChecks: (1) "What does DNS do?" → "Turns a name into an IP address." (2) "Which is reliable and confirms delivery?" → "TCP."
- lab (first real tool, Rule-0 safe): check `nmap --version` (guided, verify); `nmap scanme.nmap.org` — a target the nmap project **permits** scanning (guided, verify); explain your result — list open ports/services and which would worry you most on a production server (challenge, verify).
- core quiz (q → model answer):
  - what is an IP address → "The address that tells data which machine to reach."
  - what is a port, why many → "A numbered door for a service, so one machine runs many services separately."
  - what does DNS do → "Translates a human name into the IP of the machine."
  - TCP vs UDP → "TCP is reliable and confirms delivery; UDP is fast with no confirmation."
  - what does a firewall do, AWS equivalent → "Controls which ports are reachable and from where; in AWS a security group."
  - what is a port scan, why both sides run it → "Knocking on ports to see which services answer; attackers find ways in, defenders find exposure to fix."
  - why is an unexpected open port a concern → "Each open port is a possible entry point; an exposed service can be attacked directly."
  - what does NAT do → "Lets private machines share one public IP and hides them from direct access."
- source: Nmap permitted test target — http://scanme.nmap.org

### Day r4-cloud — Cloud Structure & Shared Responsibility
- objectives: IaaS/PaaS/SaaS; regions & AZs; apply shared responsibility.
- keyConcepts: IaaS, PaaS, SaaS, region, availability zone, shared responsibility.
- lesson:
  - "The pizza analogy": IaaS = rent the kitchen (AWS EC2), you secure everything on top; PaaS = ready oven + dough (managed DB), you deploy code; SaaS = finished pizza (Gmail), you just use it. More managed = less you must secure.
  - "Regions and AZs": a **region** is a geographic area; **availability zones** are separate data centers inside it; spread across AZs to survive a data-center failure. `!tip` Pick a region for latency and data-residency law; AZs are for surviving failures.
  - "Shared responsibility": the provider secures **of** the cloud (hardware, facilities); you secure **in** the cloud (data, access, config). `!sec` Almost every cloud breach is on the customer side — an open bucket, a leaked key, a wide security group.
- microChecks: (1) "Gmail is which model?" → SaaS. (2) "Who secures your IAM access rules?" → "You, the customer."
- lab: classify 3 services you know as IaaS/PaaS/SaaS with one-line justification (challenge, verify); for an EC2 website, list 3 things the provider secures and 3 you must secure (challenge, verify).
- core quiz (q → model answer):
  - IaaS/PaaS/SaaS one line each → "IaaS: rent raw machines you secure yourself. PaaS: deploy code on a managed platform. SaaS: use finished software like Gmail."
  - moving IaaS→SaaS, what happens to what you secure → "It decreases; the provider manages and secures more."
  - region vs availability zone → "A region is a geographic area; an AZ is a separate data center inside it with independent power and network."
  - why spread across AZs → "So that if one data center fails, the application keeps running."
  - shared responsibility in one sentence → "The provider secures of the cloud (hardware, facilities); the customer secures in the cloud (data, access, configuration)."
  - who secures your data and IAM → "You, the customer, always."
  - why most breaches are customer-side → "Misconfigurations like open buckets, leaked keys and wide security groups are customer responsibilities and easy to get wrong."
  - EC2: one thing provider secures, one you secure → "Provider: the physical server/data center. You: OS patches, firewall rules and data."
- source: AWS Shared Responsibility Model — https://aws.amazon.com/compliance/shared-responsibility-model/

### Day r5-attacks — How Attacks Actually Happen
- objectives: name common attack classes; explain the kill chain; where cloud misconfig fits.
- keyConcepts: phishing, credential stuffing, injection, misconfiguration, kill chain, lateral movement.
- lesson:
  - "The common ways in": phishing (trick a person), credential stuffing (reuse leaked passwords), injection (crafted input runs the attacker's command, e.g. SQL), misconfiguration (left open — the biggest in cloud).
  - "The kill chain": reconnaissance → initial access → privilege escalation → lateral movement → actions on objective. `!tip` defenders break any one link to stop the whole attack.
  - "Where cloud fits": `!sec` a leaked access key (initial access) → read an over-permissive IAM policy (privilege escalation) → reach other services (lateral movement) → steal data from a bucket. Every link is usually a config/access mistake, not broken crypto.
- microChecks: (1) "What is credential stuffing?" → "Reusing leaked passwords from one site on another." (2) "Single biggest source of cloud breaches?" → "Misconfiguration."
- lab: try a free guided attack walkthrough (TryHackMe intro room) (hint); map a cloud attack chain — a developer pastes an AWS access key on public GitHub; write the 4–5 kill-chain steps from finding the key to stealing data, naming each (challenge, verify).
- core quiz (q → model answer):
  - what is phishing → "Tricking a person into giving credentials or clicking a malicious link."
  - why credential stuffing works → "People reuse passwords across sites, so one leak unlocks many accounts."
  - what is an injection attack → "Sending crafted input so an app runs the attacker's command, such as SQL injection."
  - why is misconfiguration the biggest cloud source → "Open buckets, default passwords and wide access rules are easy to leave and directly expose data."
  - list kill-chain stages → "Reconnaissance, initial access, privilege escalation, lateral movement, actions on objective."
  - what is lateral movement → "Moving from one compromised system to others to expand access."
  - why break any one link → "Stopping a single step stops the whole attack from reaching its objective."
  - describe a cloud chain from a leaked key → "Leaked key = access, over-permissive policy = privilege escalation, reach other services = lateral movement, ending in data stolen from storage."
- source: MITRE ATT&CK — https://attack.mitre.org/

### Week 1 integration lab — "Auth + Crypto Integration Lab"
Mission: pull the week together in one sitting and produce a short write-up. Steps: full CloudVault clear (all 3 flags, name each real-world bug and which gate it attacks) (verify); recon with nmap on scanme.nmap.org, explain which open port would worry you most and how a security group fixes it (verify); write a 10–15 line write-up of what you attacked, the bugs, and the biggest lesson — this is the first portfolio note (verify).

# 11. TEACHING STYLE (apply to all authored content)

For every concept: **analogy first → plain technical explanation → where it's used in real life → how attackers abuse it.** Short sentences, simple words (learner's second language is English). One memorable image per concept. Always include a security/attacker angle (`!sec`). Model answers are one or two sentences, plain and correct.

# 12. PRELOADED PROGRESS (seed this learner's current state)

Seed Progress so the app opens mid-journey, matching where the learner is:
- `r1-auth`: status `done`. (Completed: lesson, CloudVault lab, quiz passed.)
- `r2-crypto`: first quiz scored core 0.58 (fail), then **rework passed at core 0.90**. Set quiz.result {core:0.58, pass:false}, rework.result {core:0.90, pass:true}, status `done` **except** leave Notes empty and status at `quiz`→ actually set status `rework` with rework passed and Notes not yet written, so the Home screen's next action is "Finish R2 Notes". (If simpler, mark r2 `done` and make the next action r3-net — but prefer showing the pending Notes step so nothing is lost.)
- `r3-net` onward: `locked`/`notStarted` per the unlock rules. Everything from r3 to the Week-13 capstone is **not yet done**.
- Streak: start at a small positive number (e.g. 2) so the UI shows a streak; reviews array may start empty except any due from r1/r2 key concepts.

Show a clear "Completed vs Remaining" summary somewhere (e.g. on the Plan screen): **Completed:** R1 Authentication/Authorization/Auditing; R2 Encryption & Hashing (via rework). **Remaining:** R3 Networking, R4 Cloud model, R5 Attacks, Week-1 integration lab, then Weeks 2–13 (AWS IAM → S3/network → detection → AWS attack paths → cloud IR → LLM basics → prompt injection → MITRE ATLAS → garak → PyRIT → build vulnerable LLM app → capstone).

# 13. DEFINITION OF DONE (self-check before finishing)

- `npm install && npm run dev` runs with no errors; app loads offline.
- Day-N flow works: finishing 5 lessons unlocks the integration lab; finishing it unlocks the exam; passing the exam unlocks the next week. Nothing depends on the real weekday. Streak counts any active calendar day.
- The 5-step lesson flow works end to end, including rework when core < 85%, and always reveals model answers next to the learner's answers.
- CloudVault lab opens and all three flaws are exploitable as described.
- Export/Import backup works; optional Gemini API key enables AI grading with graceful fallback.
- Week 1 content is present verbatim; Weeks 2–13 content is authored in the same schema and teaching style (continue across messages if truncated, using `>>> CONTINUE <path>`).
- Rulebook (incl. Rule 0) and the preloaded progress are present.

Build it now. Output the full file tree first, then every file's complete contents.

====================  COPY TO HERE  ====================

---

## How to use this

1. Open Gemini, paste everything between the two `COPY` lines.
2. If it stops mid-output, reply: `continue` (it will resume at `>>> CONTINUE <path>`).
3. Save the files, run `npm install` then `npm run dev`.
4. Weeks 2–13 lesson text is model-generated — skim it and have me (Claude) tighten any week before you rely on it, since I'm the one authoring your real curriculum.
