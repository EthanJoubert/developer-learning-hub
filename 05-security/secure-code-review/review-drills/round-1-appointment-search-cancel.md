# Round 1: Appointment search and cancel

**Date:** 2026-12-09
**Score:** 3 real findings out of ~10, no false positives, 2 unsupported claims

## The code
```java
@RestController
@RequestMapping("/api/appointments")
public class AppointmentController {

    @Autowired
    private JdbcTemplate jdbc;

    @PostMapping("/search")
    public List<Map<String, Object>> search(@RequestBody SearchRequest req) {
        String sql = "SELECT * FROM appointments WHERE clinic = '" + req.getClinic()
                   + "' AND status = '" + req.getStatus() + "'";
        return jdbc.queryForList(sql);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<String> cancel(@PathVariable Long id, Principal user) {
        try {
            jdbc.update("DELETE FROM appointments WHERE id = ?", id);
            log.info("User " + user.getName() + " cancelled appointment " + id);
            return ResponseEntity.ok("Cancelled");
        } catch (Exception e) {
            return ResponseEntity.status(500).body(e.toString());
        }
    }
}
```

## What I found
| Finding | Verdict |
|---|---|
| SQL injection in `search` | ✅ High |
| Delete doesn't check that the appointment belongs to the user (IDOR/BOLA) | ✅ High. I listed it twice. |
| Search has no authorisation, so anyone can look up any clinic | ✅ High, and a subtle one |
| Logging the username | ❌ Logging *who* did a security action is a good audit trail. The real issue on that line is string concatenation, which allows log injection. |
| Search hits the DB on every keypress | ❌ Not supported by the code. That's frontend debouncing. The real issue nearby is the missing limit. |

## Answer key: what I missed
| Problem | Type | Severity | Fix |
|---|---|---|---|
| `SELECT *` returns every column to the client | Security (excessive data exposure) | High | Name the columns and map them to a response DTO |
| No pagination or `LIMIT`, so one request can dump the table | Security + reliability | Medium | `Pageable` with a max page size |
| `e.toString()` returned to the client leaks SQL errors and table names, which also helps exploit the SQL injection | Security (information disclosure) | Medium | Log on the server; a global handler returns a generic message |
| Always returns "Cancelled", even when no row was deleted | Quality | Medium | Check the row count; 404 if 0 |
| Hard `DELETE` loses the audit history | Design | Medium | Soft cancel: `UPDATE ... SET status = 'CANCELLED'` |
| `status` not validated | Security + quality | Low | Enum + `@Valid` |
| `catch (Exception e)` hides bugs | Quality | Low | Catch specific exceptions; global handler for the rest |
| SQL in the controller; field injection | Quality | Low | Service/repository layer; constructor injection |

## Fixed version
```java
@RestController
@RequestMapping("/api/appointments")
@RequiredArgsConstructor
public class AppointmentController {
    private final AppointmentService service;

    @PostMapping("/search")
    public Page<AppointmentSummary> search(@Valid @RequestBody SearchRequest req,
                                           Pageable page, Principal user) {
        // service checks the user may view this clinic, uses a parameterised query,
        // selects only the needed columns, and caps the page size
        return service.search(user, req.clinicId(), req.status(), page);
    }

    @PostMapping("/{id}/cancel")
    public ResponseEntity<Void> cancel(@PathVariable Long id, Principal user) {
        // UPDATE appointments SET status = 'CANCELLED'
        // WHERE id = ? AND patient_id = ?   -> 0 rows = 404
        service.cancel(id, user);
        return ResponseEntity.noContent().build();
    }
}
// A @ControllerAdvice maps exceptions to generic error responses; details are logged on the server only
```

## Lessons
- I'm strong on **"who is allowed?"**, which is where the high-severity bugs are.
- Check every `return` and response body: **where does data go?**
- Ask what the code should do but doesn't: **what's missing?**
- Only report what is on the page.
