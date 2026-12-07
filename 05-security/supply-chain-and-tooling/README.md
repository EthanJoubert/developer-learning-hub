# Supply Chain and Tooling

Tools catch known patterns; they do not replace understanding. Learn what each one finds and what it misses.

- [ ] Software composition analysis (SCA): finding vulnerable dependencies (Dependabot, OWASP Dependency-Check, npm audit)
- [ ] Lock files, pinned versions and reviewing dependency updates
- [ ] Typosquatting and malicious packages
- [ ] Secret scanning in commits and history (GitHub secret scanning, gitleaks)
- [ ] What to do when a secret is leaked: rotate first, then clean up
- [ ] Static analysis (SAST): CodeQL, Semgrep, SonarQube
- [ ] Dynamic analysis (DAST): OWASP ZAP against a running app
- [ ] Container image scanning and minimal base images
- [ ] CVEs, CVSS scores and deciding what to fix first
- [ ] Software bill of materials (SBOM)

## Apply it
Add dependency scanning, secret scanning and one static analysis tool to the CI pipeline. Triage the first set of findings and record which were real and which were false positives.

Reference: [OWASP A03:2025 Software Supply Chain Failures](https://owasp.org/Top10/2025/)
