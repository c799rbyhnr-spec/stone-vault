# Project status

Date of audit: 11 December 2026. Internal name: Stone Vault. Visible name (required): Philosophy Quotes Daily.

**Nothing has been compiled, run or tested on a device.** Every item below marked "Implemented" means
"code was written and read back", not "works". Status words follow the master prompt:
Implemented / Tested / Partially implemented / Unsupported by Android / Requires physical device test.

## Phases

| Phase | State |
| --- | --- |
| 1 Feasibility | Spike code written. **Requires physical device test** (profile creation, cross-profile launch) |
| 2 Architecture | `docs/ARCHITECTURE.md` written from the actual code. No build yet |
| 3 User interface | Partially implemented: PIN, recovery, unlock, dashboard, Security Center, system info. Eight tiles are placeholders that say so |
| 4 Authentication | Partially implemented, untested. Gaps listed in `KNOWN_ISSUES.md` |
| 5 Work profile isolation | **Next.** Not started in code |
| 6 to 11 | Not started |

## Feature matrix (what the code does today)

| Feature | Status |
| --- | --- |
| Work profile creation and Profile Owner setup | Implemented, requires physical device test |
| Open vault instance across profiles | Implemented, requires physical device test (permission needs unconfirmed) |
| PIN setup, unlock, change, recovery key | Implemented, untested |
| Fingerprint (Keystore key plus BiometricPrompt CryptoObject) | Implemented, untested. Missing: PIN after restart, PIN after repeated failures |
| Auto-lock on leaving and on screen off | Implemented, untested. Only "immediately" remains (C4 done) |
| PIN lockout from 3rd failure, PIN after restart, PIN after 3 fingerprint failures | Implemented, untested |
| Phase 5: hide profile apps on lock, "keep apps active" setting | Implemented, untested (`admin/AppHider.kt`) |
| Unit tests | `PolicyTest` written, never run |
| FLAG_SECURE on the activity | Implemented, untested |
| Notification swap for philosopher quote and per-app count | Implemented, untested. Requires owner to enable Notification access |
| Google-free source scan | Run: passed on sources. Dependency graph and manifest scan only run in CI, never executed |
| Disguise Mode and the quote app | Not implemented |
| Intrusion image and Inbrekers folder | Not implemented |
| Security history and monitoring | Not implemented |
| Private Album, backups, cleanup, app management | Not implemented |
| Philosophy Quotes Daily name and icon | Implemented in code, untested. Icon from the owner's image, adaptive, no monochrome layer |

## Where things are

Project folder `stonevault/`, archive `StoneVault-phase1-4.zip` (current). `StoneVault-phase1-2.zip` is obsolete.
