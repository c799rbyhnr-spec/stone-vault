# Current phase

**Phase 5: work profile isolation.** Not started in code.

Phases 1 to 4 are not complete under the master prompt's rule (implementation, realistic testing and
documentation). They have code and documentation, but no test has been executed.

## Phase 5 scope (from the master prompt)

- Work profile setup and Profile Owner policy.
- Entry-to-vault transition and cross-profile launching.
- Hide vault apps with `setApplicationHidden` when locking, with a setting to keep them active for notifications.
- Block copying between profiles; no private file access from the ordinary profile.
- Profile state monitoring and recovery when the profile is unavailable.
- Document the real limits of binding the vault to the owner's Pixel.

## Entry conditions

1. Owner approves or rejects conflicts C1 to C6 in `DECISIONS.md`.
2. First CI build succeeds, or its compiler errors are fixed.
3. Owner runs the spike and returns both reports. Without them the cross-profile launch is unproven.
