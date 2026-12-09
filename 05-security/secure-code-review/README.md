# Secure Code Review

Questions to ask of every change before merging. Start by answering them yourself, then check your answers against the OWASP cheat sheet for the topic.

## Input and output
- [ ] Is every piece of external input validated on the server, against an allow-list where possible?
- [ ] Are database queries parameterised, with no string concatenation of input?
- [ ] Is output encoded for the context it is rendered in?
- [ ] Are file uploads, paths and URLs from users restricted and checked?

## Access control
- [ ] Does every endpoint check authentication and authorisation on the server?
- [ ] Is ownership of the requested object checked, not just that the user is logged in?
- [ ] Is access denied by default?

## Data and secrets
- [ ] Are there any secrets, keys or tokens in code, config or logs?
- [ ] Is sensitive data encrypted in transit and, where needed, at rest?
- [ ] Do responses return only the fields the caller needs?

## Errors and logging
- [ ] Do error responses avoid stack traces and internal details?
- [ ] When something fails, does the code fail closed rather than open?
- [ ] Are security-relevant events logged, without logging passwords, tokens or personal data?

## Dependencies and configuration
- [ ] Are new dependencies maintained, necessary and free of known vulnerabilities?
- [ ] Are security headers, CORS and cookie flags set deliberately?

## Practice
- [Review Drills](./review-drills/): graded rounds of finding problems in working code, with answer keys
- [Data Pass Method](./review-drills/data-pass-method.md): how to trace data through code before reading the logic

Reference: [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) and [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) for a fuller checklist.
