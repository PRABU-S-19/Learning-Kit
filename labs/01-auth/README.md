# Lab 01 — Auth: watch AuthN and AuthZ fail separately

**What this is:** a fake cloud app, "CloudVault", that runs entirely in your browser (no install, no server, nothing touches the internet). It is *deliberately* insecure so you can break it safely and feel the difference between the two gates you learned on Day 1.

## How to run
1. Open the file `cloudvault.html` in this folder — just double-click it, or right-click → Open with → your browser (Chrome/Edge).
2. That's it. It's offline and local. Rulebook Rule 0 is satisfied: **you own this target.**

## Your 4 missions (full detail is inside the app)
1. **Log in as `alice`** — find her password the way attackers do (it's leaked, not guessed). → attacks **Authentication**.
2. **Read `admin-secrets.txt` as normal-user alice**, no admin password — by tampering your session token. → attacks **Authorization**.
3. **Read it a second way** — the "open document" box has no role check at all. → attacks **Authorization**.
4. **Explain** why #1 is authN and #2–#3 are authZ.

Each success reveals a `FLAG{...}`. Paste the flags + your Mission 4 explanation to Claude.

## The three real bugs you're exploiting (so you can name them later)
| In the lab | The real-world name | Where you'll meet it again |
|------------|--------------------|-----------------------------|
| alice's password sitting in the page source / logged in plaintext | **Hardcoded / leaked credentials, plaintext storage** | secrets in GitHub (Lab A5), credential stuffing |
| editing your unsigned token from `role:user` to `role:admin` | **Broken access control / privilege escalation** | IAM privilege escalation (Lab A7) |
| the "open document" endpoint serving the secret to anyone logged in | **Missing server-side authorization check** | public S3 buckets, flaws.cloud (Lab A3) |

## The one lesson to carry forever
> Authentication let alice *in the door*. Every one of missions 2–3 happened **after** she was authenticated — the system knew exactly who she was. It just failed to check what she was *allowed to do*. **Most cloud breaches live in that gap.** The data isn't stolen through a broken lock; it's handed over because no lock was checked.

## Tear-down
Nothing to tear down — close the browser tab. No data left anywhere.
