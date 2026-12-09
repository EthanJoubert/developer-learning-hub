# Data Pass Method

Reading code top to bottom follows **steps**. Thinking in data follows **things**: pick a value and track it everywhere it goes. Do this pass first, before reading the logic.

## 1. List the types at every boundary
Requests, responses, database rows, log lines, emails and URLs. Then open each type and list its fields. If a type is an **entity**, treat it as a warning sign in both directions:
- Coming in: mass assignment (the client sets fields it shouldn't).
- Going out: excessive data exposure (the response includes fields it shouldn't).

A type named `...Response` or `...Dto` is not automatically safe. Check for entities nested inside it.

## 2. Label every field
| Label | Meaning | Rule |
|---|---|---|
| **Public** | Fine for anyone to see | No restriction |
| **Personal** | Belongs to one person (name, phone, health data) | Only the owner, or staff with a reason |
| **Secret** | Password hash, tokens, keys | Never leaves the server: not in responses, logs or URLs |
| **Server-owned** | Role, IDs, status, price, created date | The client can never set it |

Most data bugs break one of these four rules.

## 3. Fill in the table
| Field | Label | Client can set it? | Client can see it? | Logged? | Stored how? | Expires? |
|---|---|---|---|---|---|---|

Every wrong cell is a finding.

## 4. Trace important values from source to sink
Follow anything user-controlled or secret to every place it ends up:

```text
token:  new Random() ──► p.setResetToken ──► DB (plaintext)
                    ├──► email body          ✅ intended
                    ├──► log.info            ❌ secret in logs
                    └──► GET /me response    ❌ via the Patient entity
```

Security tools call this taint tracking.

## 5. Ask about the lifecycle
When is the data created, when can it change, and when must it stop existing? Tokens, sessions, codes and links need an expiry and are usually single-use. Missing lifecycle rules don't appear in the code, so you have to ask about them.

## Two-pass review
1. **Data pass (about 2 minutes):** types, labels, table, traces.
2. **Control-flow pass:** who is allowed, errors, ordering, failures.

## Rules of thumb
- Anything in the request body is controlled by the attacker.
- Who the user is comes from the authenticated principal, never from the request.
- Prices, roles and statuses are decided by the server.
- If you can't say what a framework method returns, check the docs before flagging it.

Related: [OWASP API3:2023 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) covers both mass assignment and excessive data exposure.
