# Round 2: Patient profile and password reset

**Date:** 2026-12-09
**Score:** about 2 real findings out of 11, 1 false positive

## The code
```java
@Slf4j
@RestController
@RequestMapping("/api/patients")
public class PatientController {

    private final PatientRepository patients;
    private final EmailService emailService;

    public PatientController(PatientRepository patients, EmailService emailService) {
        this.patients = patients;
        this.emailService = emailService;
    }

    @GetMapping("/me")
    public Patient me(Principal user) {
        return patients.findByEmail(user.getName());
    }

    @PutMapping("/me")
    public Patient update(@RequestBody Patient updated, Principal user) {
        Patient p = patients.findByEmail(user.getName());
        BeanUtils.copyProperties(updated, p, "id");
        return patients.save(p);
    }

    @PostMapping("/forgot-password")
    public String forgotPassword(@RequestParam String email) {
        Patient p = patients.findByEmail(email);
        if (p == null) {
            return "No account found for " + email;
        }
        String token = String.valueOf(new Random().nextInt(999999));
        p.setResetToken(token);
        patients.save(p);
        emailService.send(email, "Your reset code is " + token);
        log.info("Reset token {} sent to {}", token, email);
        return "Reset code sent";
    }
}
```

## What I found
| Finding | Verdict |
|---|---|
| The reset token is logged | ✅ High. Anyone with log access can reset any account. |
| No handling when the lookup returns `null` | ✅ Medium, partial. `update()` throws a `NullPointerException`. Fix: `Optional` + `orElseThrow`. |
| What if `save` succeeds and the email fails, or the other way round? | ✅ Low. Good system design instinct (the dual-write problem, solved by the transactional outbox), but the order here is already correct. |
| `/me` looks up by name, and names aren't unique | ❌ False positive. `Principal.getName()` returns the login username, which here is the email. Lesson: check what a framework method returns before flagging it. |
| Email might not be unique | ➖ Neutral. Uniqueness is a DB constraint you can't see here, so ask it as a question. |

I didn't give type, severity and fix for each finding.

## Answer key: what I missed
| Problem | Type | Severity | Fix |
|---|---|---|---|
| **Mass assignment:** `copyProperties(updated, p, "id")` copies `role`, `passwordHash`, `resetToken` and `email` from the client | Security | High | `UpdateProfileRequest` DTO with only the editable fields |
| **Returning the `Patient` entity** exposes `passwordHash`, `resetToken` and `role` | Security | High | `PatientResponse` DTO |
| **Weak token:** `java.util.Random` is predictable, and under a million codes can be brute-forced | Security | High | `SecureRandom`, 32+ bytes, URL-safe |
| **The token never expires** | Security | High | Expiry (~15 min), single use |
| **No rate limiting** on `/forgot-password` (brute force, email flooding) | Security | Medium | Per-IP and per-account limits |
| **User enumeration:** "No account found for…" | Security | Medium | Always say "If an account exists, we've sent a code" |
| **Token stored in plaintext** | Security | Medium | Store a hash of the token |
| **Null overwrites:** `copyProperties` copies `null` fields and erases data | Quality | Medium | Map only the fields that were sent |
| **No `@Valid`** on the update | Quality | Low | `@Valid` + constraints on the DTO |

## Fixed version
```java
@GetMapping("/me")
public PatientResponse me(Principal user) {
    return PatientResponse.from(patients.findByEmail(user.getName())
        .orElseThrow(NotFoundException::new));
}

@PutMapping("/me")
public PatientResponse update(@Valid @RequestBody UpdateProfileRequest req, Principal user) {
    Patient p = patients.findByEmail(user.getName()).orElseThrow(NotFoundException::new);
    p.setName(req.name());
    p.setPhone(req.phone());           // only editable fields
    return PatientResponse.from(patients.save(p));
}

@PostMapping("/forgot-password")      // + rate limited
public String forgotPassword(@RequestParam String email) {
    patients.findByEmail(email).ifPresent(p -> {
        String token = secureToken();  // SecureRandom, 32 bytes
        p.setResetTokenHash(sha256(token));
        p.setResetTokenExpiresAt(Instant.now().plus(15, MINUTES));
        patients.save(p);
        emailService.send(email, resetLink(token));
        log.info("Password reset requested for patient {}", p.getId());
    });
    return "If an account exists, a reset link has been sent";
}
```

## Lessons
- I read **control flow** (what happens, in what order) but not **data** (what's inside the objects).
- One question would have found three of the high/medium problems: *what fields does `Patient` have, and where do they end up?*
- This round led to the [Data Pass Method](./data-pass-method.md).
