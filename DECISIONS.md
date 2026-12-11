# Decisions

Every new requirement or decision is written here first and implemented afterwards.
Status: CONFIRMED (owner said so), PENDING (needs the owner), or DIRECTIVE (from the master prompt of 11 Dec 2026).

## A. Confirmed in the two question forms (9-11 Dec 2026)

| Topic | Decision |
| --- | --- |
| Intruder photo trigger | After **1** wrong PIN attempt on the Stone Vault PIN screen |
| Intruder photo data | Date and time, number of failed attempts. No location |
| Intruder photo storage | Encrypted, in a separate **Inbrekers** folder of the Private Album |
| Build route | GitHub Actions first |
| Auto-lock | Immediately when leaving the app (screen off always locks) |
| Cleanup schedule | 00:00 daily, Stone Vault's own cache and temp files only |
| Extra security features | None for now |
| If the work profile is refused | Try Private Space |
| Notifications outside the vault | Replaced by one Stone Vault notification with a random philosopher quote |
| Notifications inside the vault | Dashboard shows the real number, per app. Message text is never read |
| Root, bootloader, custom ROM, GrapheneOS | Not without explicit approval |

Anything the owner adds later goes in this table first, then into the phase that builds it.

## Intruder photo: how it will work and what it cannot do (built in Phase 7, with the album)

1. On the 1st wrong PIN, the unlock screen takes one front-camera photo without showing a preview.
2. The vault is locked at that moment, so the vault key is not in memory. The photo is therefore
   encrypted with a per-photo AES-256-GCM key, and that key is wrapped with an RSA public key.
   The matching private key is stored wrapped by the vault key. After a correct unlock the photos are
   decrypted, re-encrypted under the vault key and moved to the Inbrekers folder, with date, time and
   attempt count.
3. Needs the CAMERA permission, granted by the user once, inside the vault profile.

Limits, stated plainly:

- It only works on the Stone Vault PIN screen. It cannot see wrong attempts on the phone's own lock screen.
- Android 12 and later show a green camera indicator while the camera is in use. An app cannot hide it,
  so a watching person may notice.
- The photo is taken in the foreground only. Android does not allow silent background camera use.
- A typo of your own also triggers it. This was chosen knowingly.
- If the intruder turns the phone off or kills the app before the photo is saved, no photo exists.
- It records an attempt; it does not identify anyone.

## Quote notifications: how it works and what it cannot do (code in `notify/`, built in Phase 1-4 state)

A listener service inside the vault profile removes a vault app's notification and posts one Stone Vault
notification with a quote. One fixed notification id means a new quote replaces the old one, so the real
count never shows outside. The count (package name and number only) is kept for the dashboard.

Limits, stated plainly:

- **One-time setup by you.** Android only lets the user turn on Notification access, in the Work tab of
  the notification settings. An app cannot grant it to itself. The Security Center shows whether it is on.
- **Work badge.** The quote notification comes from the work profile, so Android may show a briefcase badge on it.
  The content is only a quote, but the badge says it is a work-profile app.
- **Ongoing notices stay visible.** Signal and Molly can keep a permanent "connection" notification that Android
  does not let any app remove. It shows their name. You can minimise that channel in Android settings, but not delete it.
- **Calls, alarms, downloads and media controls are left alone** on purpose, so an incoming call can still be answered.
- **Brief flash.** The real notification can appear for a moment before it is swapped.
- **Hidden apps send nothing.** If the vault apps are hidden while locked (Phase 5), they do not run and send no messages. A setting will let
  you keep them active.
- **Dashboard count is not a message count.** It counts notifications, and Signal may merge several messages into one.
- Needs the notification permission for Stone Vault. The quotes are short renderings, not citations of one translation.


## B. From the master prompt of 11 Dec 2026 (DIRECTIVE, recorded before any implementation)

| Topic | Decision |
| --- | --- |
| Visible app name and launcher label | **Philosophy Quotes Daily**. "Stone Vault" stays the internal project name and is not shown unnecessarily |
| App icon | Official reference is an image the owner still has to attach. No vault, lock, shield or fingerprint symbol unless the image has it. Image received 11 Dec 2026 and applied |
| Intrusion image | After 1 wrong PIN, front camera, subject to Android camera permission, folder "Inbrekers" (same as section A) |
| Disguise Mode | After 3 wrong PINs open a complete, working quote app. Vault stays locked, event recorded. Closing and reopening shows the normal PIN screen |
| Quote app | Categories, large collection, details, search, favourites, random, daily quote, offline, Dutch and English, no fake buttons. Must not reach vault files, album, backups, recovery keys or security logs |
| PIN after phone restart | Required before the vault opens. Fingerprint only after a PIN since the restart |
| After repeated fingerprint failures | PIN required |
| Sensitive settings | Need renewed authentication |
| Security history | Chronological, categories, search, kept until the owner deletes it, shown only inside the app |
| Lock screen | No sensitive details in notifications |
| Updates and installs | Every install and update needs owner approval. Older versions too |
| Package names | Verify against official sources. Do not trust remembered names |
| Files in Private Album | Per-folder settings, per-album fingerprint, secure trash, manual permanent delete, no share menu, no thumbnails outside the vault |
| Suspicious file (question 42) | Layered: quarantine or block that file, warn, record. Do not block the whole vault for one file |
| Backups | Manual, encrypted, several offline locations chosen by the owner, integrity checked after creation |
| Language | Dutch and English |

## C. Open conflicts and gaps (PENDING, none silently resolved)

| ID | Conflict | Facts | Recommendation | Needs |
| --- | --- | --- | --- | --- |
| C1 | PIN lockout | DECIDED 11 Dec 2026 (owner said "nou beginn", taken as approval of the recommendation): lockout from the 3rd wrong PIN, 30 s, doubling, max 1 h. Phone clock based, so it can be bypassed by changing the clock (known limit) Original facts: Code had the waiting time from the 5th failure (30 s, doubling, max 1 h). Owner chose 30 s after 3 failures. Local clock based. | Start at the 3rd failure (together with Disguise Mode): 30 s, then doubling per further failure, max 1 h | Approval |
| C2 | Camera failure | DECIDED 11 Dec 2026 (same approval): record the camera failure, do not lock the owner out. Applies when the camera is built (Phase 8) Original facts: Owner picked both "block access" and "record and continue". | Record the failure. Do not lock the owner out because of a camera fault; the PIN stays the main protection. If you want it mandatory, say so | Decision |
| C3 | Device migration | DECIDED 11 Dec 2026 (same approval): two paths, new empty vault or explicitly authorised encrypted backup restore. Applies in the backup phase Original facts: Owner chose fresh setup on a new phone and offline-backup recovery after loss. | Two documented paths: (1) new empty vault, (2) restore of an explicitly authorised encrypted backup that needs the backup passphrase or recovery key. Never silent | Approval |
| C4 | Auto-lock | DECIDED 11 Dec 2026 (same approval): only "immediately when leaving" remains; implemented in code Original facts: Approved: immediately. Code offered 30 s, 1 min, 5 min as well. | Remove the longer options so the approved rule cannot be weakened by accident | Approval |
| C5 | Disguise Mode vs isolation | DECIDED 11 Dec 2026 (same approval): same APK, separate screens and data store, vault key never in memory while locked. Applies in the Disguise Mode phase Original facts: A quote screen in the same APK cannot be technically sealed off from the vault code. A separate APK would be stronger but is a bigger architecture change. | Same APK, separate screens and data store, vault key never in memory while locked. A separate APK would be stronger but is a bigger architecture change | Approval (architecture) |
| C6 | Name and icon | RESOLVED in code on 11 Dec 2026 (not built): visible name and icon replaced. Icon art is the owner's image, enlarged to the 66dp safe-zone width; surround blended from the artwork's own edges | Check in the launcher on the Pixel | Device check |
| C7 | The "60 security answers" | Only 8 answers exist in this project (two forms). The other answers are only summarised in section 22 of the master prompt | Treat section 22 of the master prompt as the record. Ask only if a detail is missing | None |
| C8 | Restart and failure rules | IN PROGRESS 11 Dec 2026: PIN after restart (boot count) and PIN after 3 failed fingerprint tries implemented in code, untested. Renewed authentication for sensitive settings still open Original facts: PIN after restart, PIN after repeated fingerprint failures and renewed authentication for sensitive settings were required but not implemented. | Build in Phase 5 and 9 | None |



## D. Decisions 11 Dec 2026

- The owner's message "nou beginn" was read as approval of the recommendations for C1 to C5. If that reading is wrong, say so and the code is changed back.
- Fingerprint is refused after 3 failed fingerprint tries in a row (counter persisted, reset by a correct PIN). Choice of 3 is mine, not in the master prompt.
- Fingerprint is refused after a phone restart until the PIN was entered once (Settings boot count; fallback: estimated boot time).
- Phase 5: when the vault locks, installed non-system apps in the work profile are hidden with `setApplicationHidden`; they are shown again on unlock. A setting "Keep apps active while locked" skips this (default off), because hidden apps receive no messages. The list of hidden packages is stored so a killed process can still unhide them.
