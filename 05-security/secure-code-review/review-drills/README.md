# Code Review Drills

Timed practice at judging code, not just reading it. Each round is a short piece of Java/Spring code that compiles and works but contains deliberate security and quality problems, plus some code that is intentionally fine.

The goal is the AI-first skill: being able to accept, reject or fix generated code with evidence, rather than trusting it because it runs.

## How a round works
1. Read the code with no help.
2. **Data pass first:** fill in the data table (see [Data Pass Method](./data-pass-method.md)).
3. **Control-flow pass:** authorisation, error handling, ordering, failure modes.
4. For every finding, record **what + line, type (security/quality), severity, fix**.
5. Compare against the answer key and score it.

### Scoring
- +1 per real finding (half for partially right).
- −1 per false positive: flagging code that is actually fine.
- An honest "I'm not sure about X" costs nothing. A confident wrong claim costs a point.
- A finding must name a consequence: "An attacker can X, which causes Y". Vague findings ("no try/catch", "it's weak") score nothing.

## Rounds
| Round | Topic | Score | False positives | Main lesson |
|---|---|---|---|---|
| [1](./round-1-appointment-search-cancel.md) | Appointment search and cancel | 3 / ~10 | 0 (2 unsupported claims) | Check every response body and ask "what's missing?" |
| [2](./round-2-patient-profile-reset.md) | Patient profile and password reset | ~2 / 11 | 1 | Open every type: entities leak and accept too much |
| [3](./round-3-booking-queue.md) | Booking and clinic queue | ~2.5 / 12 | 2 | A `...Response` type can still nest an entity; request bodies are attacker-controlled |

## Progress
- [Review profile](./review-profile.md): strengths, weak points and next actions after each block of rounds.
