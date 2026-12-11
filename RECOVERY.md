# Recovery

## Resume command

When the owner writes **RESUME STONE VAULT**:

1. Read `PROJECT_STATUS.md`, `CURRENT_PHASE.md`, `NEXT_TASK.md`, `PROGRESS_LOG.md`, `DECISIONS.md`, `KNOWN_ISSUES.md`, `BUILD_STATUS.md`, `TEST_REPORT.md`.
2. Inspect the real files. Do not trust a past message that says a task is done.
3. Continue from `NEXT_TASK.md`. Do not restart, do not repeat finished work, do not ask for facts already written here.

## Before a usage or context limit

Stop big new tasks, update the documents above, record the last finished task and the next one, then deliver the archive.

## Where the project lives

- Folder `stonevault/`, archive `StoneVault-phase1-4.zip` (current).
- Overview page, report and design page are private claude.ai pages listed in `PROGRESS_LOG.md`. If they are unreachable, ask the owner for the files rather than guessing their content.

## Owner-side recovery

- **Recovery key:** shown once at setup. Lost key plus forgotten PIN means the vault contents cannot be recovered. There is no backdoor.
- **Signing key (Phase 11):** keep the `.jks` file and its passwords outside GitHub and outside the phone's only storage. Losing it means the app can never be updated, only reinstalled.
- **Remove the work profile:** Settings, Accounts, Work profile. This deletes everything inside it.
