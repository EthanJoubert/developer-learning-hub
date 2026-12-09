# Review Profile

An honest assessment of how I review code, based on the [drill rounds](./README.md). Update it after each block of rounds, with evidence.

## After rounds 1–3 (2026-12-09)

**In one sentence:** I review like a systems engineer (control flow, failures, access). The next step is reviewing like a data engineer: what's inside each object, who sets each field, and where it ends up.

### Strengths
| Strength | Evidence |
|---|---|
| Spotting the classic vulnerabilities | SQL injection found straight away (round 1) |
| Authorisation on direct access | Round 1: both the delete IDOR and the read-side missing authorisation on `search` |
| Systems and reliability thinking | Save vs email ordering (round 2), email uniqueness (round 2), double booking (round 3), all unprompted |
| A growing sense for privacy | Round 2: no data exposure found. Round 3: `reason` leaking to the queue screen and logs. |
| Honest when unsure | "idk" on the confirm endpoint (round 3) instead of guessing |

### Weak points, in priority order
1. **Not looking inside types (biggest gap).** I missed the most serious problem in every round, each time inside a type: `SELECT *` (1), the returned `Patient` entity (2), and `Patient` nested in `AppointmentResponse` (3), even with a hint.
2. **Trusting fields that should come from the server.** Mass assignment of `role` (2), `patientId` and `price` in the body (3). My authorisation checks work for IDs in the URL, not for identity in the body.
3. **Framework knowledge gaps, causing errors both ways.** False positives: `Principal.getName()`, JPA ID generation, `UUID.randomUUID()`. Missed: `@Valid` without constraints, `copyProperties`, Jackson serialising whole entities.
4. **Vague findings, with false positives rising** (0 → 1 → 2). "No try/catch", "what if it fails" and "it's weak" don't name a consequence.
5. **Skipping process steps.** No type, severity or fix in any round. Skipped the data table in round 3, which is where the misses were.
6. **Lifecycle and "what's missing".** Token expiry missed twice; leaked errors and missing limits missed in round 1.

### Next actions
- [ ] Do the [data pass](./data-pass-method.md) and table on every review, starting with round 4.
- [ ] Give what + line, type, severity and fix for every finding.
- [ ] Write every finding as "An attacker can X, which causes Y", or ask it as a question.
- [ ] Study OWASP API Security Top 10: [API1 BOLA](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) and [API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/).
- [ ] Learn the Spring/JPA behaviour I review: Jackson serialisation, entity vs DTO, how `@Valid` works, the JPA entity lifecycle, and Spring Security's `Principal`.
- [ ] Read the [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) for token creation, storage and expiry.

### Self-assessment
Secure code review: **Level 1–2** (awareness, moving towards working knowledge). Reliable on injection and direct-access authorisation; not yet reliable on data exposure, mass assignment or token lifecycle.
