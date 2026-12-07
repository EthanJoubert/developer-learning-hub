# API Security

Based on the OWASP API Security Top 10:2023. Most of these are authorisation and resource-limit problems that frameworks do not solve for you.

- [ ] API1 Broken Object Level Authorization — can user A read user B's record by changing an ID?
- [ ] API2 Broken Authentication
- [ ] API3 Broken Object Property Level Authorization — over-exposure in responses and mass assignment in requests
- [ ] API4 Unrestricted Resource Consumption — rate limits, page sizes, payload sizes and timeouts
- [ ] API5 Broken Function Level Authorization — can a normal user call an admin endpoint?
- [ ] API6 Unrestricted Access to Sensitive Business Flows
- [ ] API7 Server Side Request Forgery
- [ ] API8 Security Misconfiguration — CORS, verbose errors, missing security headers
- [ ] API9 Improper Inventory Management — old versions and forgotten endpoints
- [ ] API10 Unsafe Consumption of APIs — trusting third-party responses

## Apply it
For each endpoint in the Appointment & Queue Management API, record who may call it, which objects they may access and what input limits apply. Write a test that proves one user cannot access another user's data.

Reference: [OWASP API Security Top 10:2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
