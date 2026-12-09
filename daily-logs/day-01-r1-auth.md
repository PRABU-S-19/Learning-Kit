# Day 1 — Authentication, Authorization & Auditing (R1)

## In one sentence
Authentication proves *who you are*, authorization decides *what you are allowed to do*, and auditing records *what you actually did*.

## The analogy that stuck
The airport:
- **Passport check = Authentication (authN)** — proves identity.
- **Boarding pass check = Authorization (authZ)** — decides which flight/seat you may take.
- **CCTV cameras = Auditing** — records everything for later. (In AWS, this is CloudTrail.)
You can pass the passport check and still be stopped at the gate for the wrong flight.

## Key ideas
- Authentication uses **factors**: something you **know** (password), **have** (phone code), **are** (fingerprint). Two together = **MFA**.
- After you log in, the system gives you a **session token** so you don't retype your password every click.
- Authorization checks your identity against **permissions** before every action.
- **Least privilege** = give the minimum access needed, nothing more. It limits the damage when an account is misused.
- In AWS, **IAM** does both authN and authZ; **CloudTrail** does the auditing.

## What I saw in the lab (CloudVault)
- **M1 (authN break):** found alice's password `sunshine` leaked in the page source — logged in as her. Identity faked.
- **M2 (authZ break #1):** edited my own session token role from `user` to `admin` → read the admin file. Broken access control / privilege escalation.
- **M3 (authZ break #2):** opened `admin-secrets.txt` directly — the endpoint checked no role at all. Missing authorization check.

## Security angle (the forever lesson)
Most cloud breaches are **authorization** mistakes, not broken passwords or broken crypto. The system often knows exactly who you are — it just fails to check what you're *allowed* to do. An open S3 bucket, an over-permissive IAM policy: nobody picked a lock; the door was left unlocked.

## Where I got stuck (to reinforce later)
- Hashing vs plaintext storage (fixed on retry: sites store the *hash*, never the real password).
- Needed the full "why both" for TLS (asymmetric to set up the key, symmetric for speed).

## Tomorrow's first task
Finish R2 (grade the retest → Notes), then start R3: Networking for Security.
