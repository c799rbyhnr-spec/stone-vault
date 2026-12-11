# Test report

Rule: a test is marked Passed only if it was executed. As of 11 December 2026 **no test of the real app or its Kotlin code has been executed.** One exception: a Java port of the crypto and lockout logic was run (see the last section).

| Area | Test | Status |
| --- | --- | --- |
| Build | Debug APK compiles | Not run |
| Google scan | Source scan | **Passed** (sources only) |
| Google scan | Dependency graph and merged manifest | Not run |
| Work profile | Creation, availability, cross-profile launch, app hiding, disabled behaviour | Not run, requires device |
| Authentication | PIN create and verify, wrong PIN, lockout, recovery key | Not run |
| Authentication | Fingerprint, invalidation after new fingerprint, restart behaviour | Not run, requires device |
| Disguise Mode | All items in master prompt section 27 | Not implemented |
| Intrusion image | All items | Not implemented |
| Private Album | All items | Not implemented |
| Cleanup | All items | Not implemented |
| Security | Permissions, network, isolation, backup, logs | Not run |
| Unit tests | `Aead`, `Base32`, PIN flow | None written yet |
| Unit | `PolicyTest` (lockout delays, fingerprint rules) written 11 Dec 2026 | Not run |

## Logic check in Java (11 Dec 2026, executed)

`tools/logic-check/PortTest.java` re-implements `Aead`, `Base32` and the lockout rule in Java (same algorithms and parameters) because this workspace has a JDK but no Kotlin compiler and no Android SDK. Run with `javac PortTest.java && java PortTest`. Result: **19 passed, 0 failed**.

Covers: AES-GCM round trip; rejection of a wrong key, wrong AAD and tampered data; PBKDF2 (600,000 rounds) determinism; PIN unwrap right and wrong; recovery key unwrap and text round trip; Base32 RFC 4648 vector and 2,000 random round trips; lockout delays 0, 30 s, 60 s, 120 s and the 1 h cap.

Limits: this proves the design and the algorithms, not the Kotlin code. A typo in the real files would not show. `PolicyTest` and the real classes are still run by CI only. Nothing about Android behaviour (work profile, fingerprint, app hiding, restart rule, notifications) was tested.
