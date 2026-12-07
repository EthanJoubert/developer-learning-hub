# Threat Modelling

Find design flaws before they become code. Insecure design (OWASP A06) cannot be fixed by a better implementation.

- [ ] The four questions: What are we working on? What can go wrong? What are we going to do about it? Did we do a good enough job?
- [ ] Data flow diagrams: processes, data stores, external entities and trust boundaries
- [ ] STRIDE: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege
- [ ] Abuse cases alongside use cases
- [ ] Choosing mitigations: mitigate, eliminate, transfer or accept
- [ ] Recording threats and decisions so they can be revisited

## Apply it
Draw a data flow diagram of the Appointment & Queue Management API, mark every trust boundary, apply STRIDE to each element that crosses a boundary, and record the threats and mitigations as an architectural decision.

References:
- [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/)
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
