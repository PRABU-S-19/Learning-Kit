# ✅ Master Checklist — Cloud Security + AI Red Teaming

Rules for this file: a concept is done only when **T**heory, **L**ab and **Q**uiz are all checked (Rulebook Rule 1). Claude updates this at the end of every session. The first unchecked box = where we resume.

Legend: `[x]` done · `[ ]` pending · 🏗️ = we build this lab ourselves · 🌐 = free online lab, no AWS account needed · ☁️ = needs own AWS account (deferred until Rule 5 allows)

---

## Phase R — Revision Sprint (Days 1–5)

### R1. Authentication, Authorization, Auditing
- [x] T — airport analogy, factors/MFA, sessions & tokens, policies, least privilege *(2026-11-25)*
- [x] L — 🏗️ CloudVault: captured all 3 flags, broke authN once + authZ two ways *(2026-12-01)*
- [x] Q — retry passed 2026-11-30 (hashing + TLS both correct on second pass)

### R2. Networking for Security
- [ ] T — IP addresses, ports, TCP vs UDP, DNS, the TLS handshake, firewalls, NAT
- [ ] L — 🌐 `nmap` against scanme.nmap.org (legally permitted target) + reading your own machine's open ports
- [ ] Q

### R3. Cloud Structure & Shared Responsibility
- [ ] T — what "cloud" physically is, regions/AZs, IaaS/PaaS/SaaS, shared responsibility model, how AWS billing of attacks works
- [ ] L — 🌐 map 3 real apps you use to IaaS/PaaS/SaaS + responsibility table exercise
- [ ] Q

### R4. How Attacks Actually Happen
- [ ] T — phishing, credential stuffing, injection, misconfiguration, MITM, malware, the attack kill-chain; where cloud fits
- [ ] L — 🌐 TryHackMe free intro room (attack walkthrough)
- [ ] Q

### R5. Checkpoint
- [ ] Q — 25-question mixed exam across R1–R4; below 70% → targeted re-teach before Phase A

---

## Phase A — AWS Cloud Security (Days 6–45)

### A1. AWS Orientation
- [ ] T — core services tour: EC2, S3, VPC, Lambda, RDS, IAM — what each is, with real-company examples
- [ ] L — 🌐 AWS Skill Builder free course navigation + architecture reading exercise
- [ ] Q

### A2. IAM Deep Dive ⭐ (the most important module in the program)
- [ ] T — users/groups/roles, policy JSON anatomy, evaluation logic (explicit deny > allow), access keys, MFA, least privilege
- [ ] L — 🏗️ IAM Policy Dojo (labs/02-iam): read & fix broken policies, predict allow/deny outcomes
- [ ] Q

### A3. S3 & Data Security
- [ ] T — bucket policies vs ACLs, public access blocks, encryption at rest (KMS), presigned URLs
- [ ] L — 🌐 flaws.cloud levels 1–3 (real misconfigured S3, built to be attacked)
- [ ] Q

### A4. Network Security in AWS
- [ ] T — VPC, subnets public/private, Security Groups vs NACLs, bastion vs SSM
- [ ] L — 🏗️ design exercise: draw + justify a secure 3-tier VPC; Claude attacks the design on paper ☁️ build-for-real later
- [ ] Q

### A5. Secrets & Key Management
- [ ] T — KMS, Secrets Manager, key rotation, envelope encryption, why secrets in code/env leak
- [ ] L — 🏗️ secret-hunt lab: find the 5 leaked secrets in a sample repo (labs/03-secrets)
- [ ] Q

### A6. Logging, Detection & Monitoring
- [ ] T — CloudTrail, CloudWatch, GuardDuty, Config, Security Hub — who detects what
- [ ] L — 🌐 flaws2.cloud **defender track** (investigate a real attack from logs, free, no account)
- [ ] Q

### A7. Cloud Attack Paths
- [ ] T — metadata service credential theft (SSRF→keys), privilege escalation patterns, lateral movement in cloud
- [ ] L — 🌐 flaws.cloud levels 4–6 · ☁️ CloudGoat scenario (when account exists)
- [ ] Q

### A8. Incident Response in the Cloud
- [ ] T — containment with IAM (kill keys, not servers), evidence in CloudTrail, the IR lifecycle
- [ ] L — 🏗️ tabletop: Claude plays attacker leaving a CloudTrail trail, you investigate (labs/04-ir-tabletop)
- [ ] Q

### A9. Capstone A — Architecture Security Review
- [ ] L — full security review of a sample 3-tier architecture (same skill your Aerovant architect project needs): findings doc with severity + fixes
- [ ] Q — defend your review against Claude's challenge questions

---

## Phase B — AI Security Foundations (Days 46–70)

### B1. How LLMs Actually Work (just enough)
- [ ] T — tokens, context window, system vs user prompts, temperature; RAG; agents & tool-calling
- [ ] L — 🏗️ prompt playground: watch system-prompt and context behavior directly (labs/05-llm-basics, local model via Ollama — free)
- [ ] Q

### B2. Prompt Injection (direct & indirect)
- [ ] T — OWASP LLM01, why it's unsolved, injection via documents/webpages (indirect)
- [ ] L — 🌐 Gandalf (all levels) + PortSwigger LLM lab #1
- [ ] Q

### B3. Insecure Output Handling & Excessive Agency
- [ ] T — LLM output as untrusted input, agents with too much power, confused deputy
- [ ] L — 🌐 PortSwigger LLM labs (remaining)
- [ ] Q

### B4. Sensitive Data Leakage
- [ ] T — system prompt extraction, training-data leakage, PII handling in AI apps
- [ ] L — 🌐 Crucible (Dreadnode) beginner challenges
- [ ] Q

### B5. Defenses & Guardrails
- [ ] T — input/output filtering, guardrail frameworks, least-privilege for AI agents, human-in-the-loop
- [ ] L — 🏗️ add a guardrail to the B1 playground and try to get past your own defense
- [ ] Q

### B6. AI Threat Modeling
- [ ] T — MITRE ATLAS walkthrough, threat-modeling an AI feature, where cloud security meets AI security
- [ ] L — 🏗️ threat-model a realistic AI product feature end to end
- [ ] Q

---

## Phase C — Red Team Practice & Capstone (Days 71–90)

### C1. Automated AI Red Teaming Tools
- [ ] T+L — run **garak** against a local model; read and interpret its report
- [ ] T+L — **PyRIT** basics: what industry red teams automate

### C2. Capstone — Build, Attack, Defend 🏗️⭐
- [ ] Build: small LLM chatbot app with intentional weaknesses (local; ☁️ Bedrock optional)
- [ ] Attack: red-team it with everything from Phase B; document each finding properly (severity, impact, reproduction)
- [ ] Defend: guardrails + authZ + logging; retest and show the before/after
- [ ] Q — final oral exam: explain the whole capstone like presenting to a client

### C3. Portfolio
- [ ] Write-up 1: flaws.cloud journey (cloud attack thinking)
- [ ] Write-up 2: one Crucible/PortSwigger AI challenge
- [ ] Write-up 3: the capstone (build-attack-defend)
- [ ] Publish on GitHub (and optionally LinkedIn)

---

**Progress:** R1 fully complete (theory + lab + quiz). Next action: **R2 — Encryption & Hashing (in the Learning Desk dashboard).**
