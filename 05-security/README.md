# Security

Learn to write code that is secure by default, not to become a penetration tester. The goal is to recognise insecure patterns while designing, writing and reviewing code, and to know which control fixes them.

The structure follows published OWASP material rather than an invented syllabus, so every topic maps to a reference you can go deeper on.

## Topics
- [Fundamentals](./fundamentals/) — the security mindset: CIA, trust boundaries, least privilege, defence in depth
- [OWASP Top 10](./owasp-top-10/) — the most critical web application risks (2025 edition)
- [API Security](./api-security/) — the OWASP API Security Top 10 (2023 edition)
- [Threat Modelling](./threat-modeling/) — finding design flaws before writing code
- [Secure Code Review](./secure-code-review/) — a checklist for reviewing my own code and pull requests
- [Supply Chain and Tooling](./supply-chain-and-tooling/) — dependencies, secrets and automated scanning in CI

Authentication, sessions and password storage live in [Backend Engineering → Authentication](../03-backend-engineering/authentication/). This section links to it rather than repeating it.

## Suggested order
1. Fundamentals, so the vocabulary makes sense.
2. OWASP Top 10, one category at a time, alongside the matching PortSwigger Web Security Academy labs.
3. API Security, applied to the Appointment & Queue Management API.
4. Threat Modelling, on that API's design.
5. Secure Code Review, as a habit on every pull request from then on.
6. Supply Chain and Tooling, wired into the CI pipeline from [DevOps & Cloud](../04-devops-cloud/).

## Practical progression
1. Run OWASP Juice Shop locally in Docker and find vulnerabilities in it before reading the solutions.
2. For each OWASP Top 10 category, exploit it in a lab, then explain how the fix works in a learning note.
3. Threat model the Appointment & Queue Management API and record the threats and mitigations.
4. Review the API against the secure code review checklist and fix what you find.
5. Add dependency scanning, secret scanning and static analysis to its CI pipeline.

## Core references
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [OWASP API Security Top 10:2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP Top 10 Proactive Controls](https://owasp.org/www-project-proactive-controls/v4/en/introduction) — the defensive counterpart to the Top 10
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — concise, practical guidance per topic
- [OWASP Developer Guide](https://devguide.owasp.org/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — a detailed checklist of verifiable security requirements
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free, hands-on labs
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — a deliberately insecure app to practise on

Only test systems you own or are explicitly allowed to test, such as local labs and Juice Shop.
