# Day 2 — R2: Encryption & Hashing

**Topic:** symmetric vs asymmetric, TLS handshake, hashing, encryption at rest vs in transit, key management
**Result:** First quiz 58% core (below the 85% bar) → rework **passed at 90%**. Lab and explain-back done.
**Source:** [Cloudflare — What is TLS?](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/)

---

## The concepts (how to remember them)

- **Symmetric** = *one key* locks and unlocks. Fast and strong (AES). Problem: how do you hand the key to the other person without a spy copying it?
- **Asymmetric** = *two keys*. A **public key** anyone can lock with, a **private key** only you can unlock with. Solves key-sharing, but it's slow.
  - Memory hook: *a public mail slot anyone can post into, and a private door only you can open.*
- **TLS handshake** = **asymmetric for the introduction, symmetric for the conversation.** Asymmetric safely agrees on a shared key, then both sides switch to fast symmetric for the actual data. Each covers the other's weakness.
- **Hashing** = a *one-way* fingerprint. You cannot reverse it. Sites store the **hash** of your password, never the password. At login they hash what you typed and compare fingerprints.
  - Red flag: *if a site can email you your real password, they stored it in plaintext.*
- **At rest vs in transit:** at rest = stored data encrypted on disk (e.g. AWS KMS). In transit = data protected while moving (TLS/HTTPS). A real security review checks **both**.
- **Key management is the weak point:** modern crypto is effectively unbreakable, so attackers steal keys or find unencrypted copies. The failure is almost always configuration/key handling, not the math.

---

## Quiz — my answers vs the model answers

### Core questions

**Q1. What is the difference between symmetric and asymmetric encryption?**
- *My answer:* "symetric - 1 key for encrypt and decrypt - fast … assymetric - 2 keys separate for encrypt and decrypt - slow"
- *Model answer:* Symmetric uses one shared key to lock and unlock; asymmetric uses a public key to lock and a private key to unlock.
- *Grade:* ✅ **Correct** — right on both, and you added the speed difference.

**Q2. Why does TLS use both asymmetric and symmetric encryption?**
- *My answer:* "symmetric for fastest single-key … asymmetric slow, 2 keys public/private for encryption and decryption"
- *Model answer:* Asymmetric safely sets up a shared key during the handshake; symmetric then encrypts the data quickly.
- *Grade:* 🟡 **Partial** — you had fast vs slow, but missed that asymmetric *sets up the shared key* and then symmetric encrypts the data.

**Q3. What problem does asymmetric encryption solve that symmetric alone cannot?**
- *My answer:* "asymmetric is main to trust each other … once both keys shared securely it changes to symmetric for fast interaction"
- *Model answer:* Safely sharing a key with someone without a spy copying it in transit.
- *Grade:* 🟡 **Partial** — close. Say it plainly: it solves **safe key sharing** without a spy copying the key.

**Q4. Why do websites store a hash of your password instead of the password?**
- *My answer:* "passwords are never stored, only as hash values … the same password makes the same hash to login"
- *Model answer:* So that if the database leaks, attackers get fingerprints they cannot reverse into the real passwords.
- *Grade:* 🟡 **Partial** — correct mechanism, but you didn't say *why it matters*: a leak gives attackers unusable fingerprints.

**Q5. Give one example of encryption at rest and one of encryption in transit.**
- *My answer:* "encryption at rest - aws kms; encryption in transit - tls in google"
- *Model answer:* At rest: files encrypted on disk with KMS. In transit: a web page loaded over TLS/HTTPS.
- *Grade:* ✅ **Correct.**

**Q6. In real breaches, why do attackers rarely break the encryption itself?**
- *My answer:* "encryption has a separate key to decrypt the data, which is highly secured"
- *Model answer:* Modern crypto is effectively unbreakable, so they steal keys or find unencrypted copies; the weak point is key management and configuration.
- *Grade:* ❌ **Wrong** — this was the key miss. The point is attackers go *around* the crypto (steal keys / find plaintext), because breaking the math is infeasible.

### Stretch questions

**S0 (MCQ). A site is hacked and the password database is stolen. Why is it better if passwords were hashed, not encrypted?**
- *My answer:* "A hash cannot be reversed, so there is no key that can unlock all passwords" ✅ **Correct.**
- *Why:* A hash is one-way. With encryption, a stolen key unlocks every password; with hashing, there's no key to steal.

**S1 (scenario). Open your bank with https — what happens in the TLS handshake, and why not use asymmetric for the whole session?**
- *My answer:* "website shares its digital cert … browser uses both — asymmetric only for connection, then switches to symmetric which is fast … asymmetric is slow and not suited for interaction"
- *Model answer:* Server sends its certificate and public key; browser checks the certificate to confirm it's the real bank; using asymmetric they agree on a shared secret key; then both switch to symmetric for the data. Asymmetric is too slow for the whole session.
- *Grade:* 🟡 **Partial** — you had cert, asymmetric-then-symmetric, and the speed reason. You didn't say the browser *checks the certificate to confirm it's the real bank*, or that the two sides *agree on a shared secret key*.

**Score:** core 0.58, stretch 0.75, total 0.625 → below the 85% bar, so the dashboard opened a rework.

---

## Lab — classify at-rest vs in-transit for 3 apps

My table:
| App | Encryption at rest | Encryption in transit |
|-----|-------------------|----------------------|
| Instagram | photos encrypted on server storage | TLS between phone and server |
| WhatsApp Web | photos encrypted on server storage | TLS between system and server |
| Claude | chats encrypted on server storage | TLS between account and server |

*Review:* ✅ Genuine and correct — both columns filled, terms used right. Two wording fixes:
- "or system storage if needed" was vague — pick one clear example (browser cache, or laptop disk via BitLocker).
- "TLS between **account** and server" → TLS is between a **device/browser** and the server, not an account (an account is a login, not a network endpoint).
- *AWS tie-in:* S3 server-side encryption with KMS = at rest; HTTPS/TLS endpoints (CloudFront, load balancer) = in transit.

---

## Explain-back (my own words) — feedback

Score 55. What I got right: keys, hashes, TLS uses a certificate, symmetric vs asymmetric named correctly.

Misconceptions to fix:
- I said passwords are "never saved in server" — the server **does** save the *hash*, just not the password.
- I implied hashing is optional/reversible ("if needed") — a hash is **one-way** and cannot be turned back.
- I called the certificate "the thing that makes the connection secure" — the certificate **proves identity**; the handshake keys protect the data.
- I only tied encryption to "sending to the server" (transit) — it also protects **stored** data (at rest).

---

## Rework retest — PASSED (90%)

After re-teaching, the 5-question retest:

1. **Symmetric is fast — its main problem when two people are far apart?** → "key distribution: securely sharing the single secret key." ✅
2. **In TLS, job of asymmetric vs symmetric?** → "asymmetric handles the handshake/setup, symmetric handles the data transfer." 🟡 (should add: the setup *creates a shared key* that symmetric then uses)
3. **Why is a stored hash less dangerous than a stored password?** → "hashing is one-way, cannot be reversed." ✅
4. **How does a site check your password if it only keeps the hash?** → "hash what you typed and compare to the stored hash." ✅
5. **Strong encryption is used but data is still stolen — one reason?** → "stolen credentials / phished login / stolen session token." ✅

**Rework result: core 0.9 → PASS.** R2 cleared.

---

## One-line takeaway

Encryption is rarely broken — **keys get stolen and data gets left unencrypted**. Hashing is a one-way fingerprint; TLS uses asymmetric to agree a key, then symmetric to talk fast.
