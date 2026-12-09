# Round 3: Booking and clinic queue

**Date:** 2026-12-09
**Score:** about 2.5 real findings out of 12, 2 false positives

## The code
```java
// Entities (database), with the same Patient as round 2
@Entity class Patient     { Long id; String fullName; String email; String phone;
                            String passwordHash; String resetToken; String role; }
@Entity class Appointment { Long id; Patient patient; Long clinicId; LocalDateTime slot;
                            String reason; BigDecimal price; String status; String confirmToken; }

// Request/response types
public record BookingRequest(Long clinicId, LocalDateTime slot, String reason,
                             Long patientId, BigDecimal price) {}
public record AppointmentResponse(Long id, LocalDateTime slot, String status, Patient patient) {}
public record QueueEntry(Long appointmentId, String patientName, LocalDateTime slot, String reason) {}

@Slf4j
@RestController
@RequestMapping("/api/appointments")
@RequiredArgsConstructor
public class BookingController {

    private final AppointmentRepository appointments;
    private final PatientRepository patients;

    @PostMapping
    public AppointmentResponse book(@Valid @RequestBody BookingRequest req, Principal user) {
        Patient patient = patients.findById(req.patientId()).orElseThrow(NotFoundException::new);
        Appointment a = new Appointment();
        a.setPatient(patient);
        a.setClinicId(req.clinicId());
        a.setSlot(req.slot());
        a.setReason(req.reason());
        a.setPrice(req.price());
        a.setStatus("BOOKED");
        a.setConfirmToken(UUID.randomUUID().toString());
        appointments.save(a);
        log.info("Booked appointment for {} reason={}", patient.getEmail(), req.reason());
        return new AppointmentResponse(a.getId(), a.getSlot(), a.getStatus(), patient);
    }

    @GetMapping("/queue/{clinicId}")      // shown on the waiting-room screen
    public List<QueueEntry> queue(@PathVariable Long clinicId) {
        return appointments.findTodayByClinic(clinicId).stream()
            .map(a -> new QueueEntry(a.getId(), a.getPatient().getFullName(), a.getSlot(), a.getReason()))
            .toList();
    }

    @GetMapping("/{id}/confirm")          // link sent in the booking email, so no login
    public String confirm(@PathVariable Long id, @RequestParam String token) {
        Appointment a = appointments.findById(id).orElseThrow(NotFoundException::new);
        if (!a.getConfirmToken().equals(token)) throw new ForbiddenException();
        a.setStatus("CONFIRMED");
        appointments.save(a);
        return "Confirmed";
    }
}
```

## What I found
| Finding | Verdict |
|---|---|
| The queue shows `reason` on the waiting-room screen | ✅ High. Health data. Only half the problem: full names are shown too, and the endpoint has no authentication. |
| `book` logs the reason | ✅ High. It also logs the email, which is personal data. |
| No check whether a booking already exists | ✅ Medium, partial. The real gap is that nothing checks the slot is free or in the future. Needs a DB unique constraint too, because of race conditions. |
| The appointment ID isn't set before saving | ❌ False positive. JPA generates it on `save()` (`@GeneratedValue`). |
| The confirm token is weak | ❌ False positive. `UUID.randomUUID()` uses `SecureRandom` (122 random bits). This was the trap that looked like `new Random()` from round 2. |
| No validation, what if the booking fails | ➖ Too vague to count |
| "Not sure about `/{id}/confirm`" | ➖ Honest. No penalty. |

I skipped the data table and didn't give type, severity and fix.

## Answer key: what I missed
| Problem | Type | Severity | Fix |
|---|---|---|---|
| **`patientId` comes from the client**, so anyone can book for any patient | Security (BOLA) | High | Take the patient from `Principal`; remove `patientId` from the request |
| **`AppointmentResponse` nests the `Patient` entity** (`passwordHash`, `resetToken`, `role`). Combined with the row above, looping over `patientId` collects every patient's hash and reset token: account takeover. | Security | Critical | `PatientSummary(id, fullName)` DTO, or leave it out |
| **`price` comes from the client**, so you can book for 0.00 | Security (business logic) | High | Look up the price on the server |
| **The queue shows full names with no authentication**, so anyone can try each `clinicId` | Security | High | Ticket numbers or initials; limit access to the screen device or staff |
| **`@Valid` does nothing**, because `BookingRequest` has no constraints | Quality + security | Medium | `@NotNull`, `@Future`, `@Size` on the record fields |
| **`GET` changes state on confirm.** Email scanners and link previewers confirm automatically. | Security + design | Medium | GET shows a page; a button sends `POST` |
| **The confirm token never expires and isn't cleared after use** | Security | Medium | Set it to `null` on use; add an expiry |
| **No status check before confirming**, so a cancelled appointment can be confirmed | Quality | Medium | Only allow `BOOKED` → `CONFIRMED` |
| **`getConfirmToken()` can be null**, which throws a `NullPointerException` and returns 500 | Quality | Low | `token.equals(a.getConfirmToken())` or a null check |
| **`status` is a `String`** | Quality | Low | Enum |

**Intentionally fine:** the confirm endpoint having no login. Token-based email links are standard, provided the token is random, expires and works only once.

## The data table I should have done
| Field | Label | Client can set it? | Client can see it? | Logged? | Expires? |
|---|---|---|---|---|---|
| `BookingRequest.patientId` | Server-owned (identity) | ❌ **yes** | — | — | — |
| `BookingRequest.price` | Server-owned | ❌ **yes** | — | — | — |
| `BookingRequest.slot`, `clinicId` | Personal / Public | ✅ but ⚠️ **unvalidated** | ✅ | — | — |
| `BookingRequest.reason` | Personal (health) | ✅ but ⚠️ **unvalidated** | ❌ **on the queue screen** | ❌ **yes** | — |
| `AppointmentResponse.patient` | Contains secrets | — | ❌ **passwordHash, resetToken, role** | — | — |
| `patient.email` | Personal | — | ✅ owner | ❌ **yes** | — |
| `QueueEntry.patientName` | Personal | — | ❌ **anyone, no auth** | — | — |
| `confirmToken` | Secret | — | ✅ owner, by email | — | ❌ **never, reusable** |

The table finds the critical row and most of the high ones without reading the logic.

## Lessons
- A `...Response` type is not automatically safe. Open every nested type.
- **Anything in the request body is controlled by the attacker.** Identity, price and role come from the server.
- If I call something weak, I must name the attack.
- Know the framework: JPA ID generation, `UUID.randomUUID()`, `@Valid` without constraints.
