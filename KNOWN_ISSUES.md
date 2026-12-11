# Known issues

## Blocking

- K1. Never compiled. Expect compiler errors. The code was written without an Android SDK.
- K2. (Resolved in code, 11 Dec 2026, not built) Official icon applied from the owner's image: artwork as adaptive background (`drawable-nodpi/ic_launcher_art.png`), empty foreground, no monochrome layer. Still to check on the phone: how it looks in the launcher, and that circle masks only touch the extreme book page tips and lintel ends.
- K3. (Resolved in code, not built) Visible name is now Philosophy Quotes Daily in `strings.xml`, screens, fingerprint prompt, notification title, channel and profile name. "Stone Vault" remains only in code comments, package names and documents. The disguise-mode name must be re-checked once that mode exists.
- K3a. Status-bar notification glyph is a new simple columns-and-book silhouette, not the artwork. No monochrome launcher layer, so Android themed icons will not recolour the icon.

## Spec gaps in the code

- K4. (Fixed in code, untested) Fingerprint is refused after a restart until the PIN was entered (boot count, fallback estimated boot time).
- K5. (Fixed in code, untested) 3 failed fingerprint tries in a row, or Android's own fingerprint lockout, force the PIN. The limit of 3 is my choice.
- K6. Sensitive settings (PIN change, fingerprint switch, auto-lock) do not ask for fresh authentication. PIN change asks for the current PIN, the rest do not.
- K7. (Fixed in code, untested) Longer auto-lock options removed.
- K8. (Partly fixed) Lockout now starts at the 3rd wrong PIN. Still uses the phone clock, so changing the clock can shorten the wait.
- K9. No Disguise Mode, no quote app, no camera code, no security history.
- K10. Quote bank has 17 quotes. The quote app needs a large collection.

## Unverified facts

- K11. Gradle plugin and library versions (AGP 8.7.3, Kotlin 2.0.21, Compose BOM 2024.12.01) are from memory.
- K12. `compileSdk` and `targetSdk` are 35. Android 17's real level is not checked.
- K13. Package names `org.thoughtcrime.securesms` and `im.molly.app` in the manifest `<queries>` are from memory (the master prompt says to verify them).
- K14. `CrossProfileApps.startMainActivity` from the main profile into the work profile may need conditions not confirmed.
- K15. `DevicePolicyManager.setProfileEnabled` and the exact user restrictions set in `ProvisioningManager` are untested on Android 17.
- K16. Termux build script is untested and may be impossible on arm64 without an arm64 Android SDK.
- K17. No `gradlew`. CI installs Gradle 8.9.
- K18. Argon2id appears in the first report. The code uses PBKDF2-HMAC-SHA256, 600,000 rounds. The code is correct and the report is outdated.

## Platform limits (not bugs)

See `docs/LIMITATIONS.md`: work-profile badge, hidden apps do not run, camera indicator cannot be hidden, other apps' caches cannot be cleaned, permanent connection notifications cannot be removed, quote notification may flash the real one first.
- K19. Phase 5 app hiding is untested. Unknown: whether hidden apps lose already running processes at once, whether `getInstalledApplications` lists every app of the profile, and whether Android 17 changes `setApplicationHidden`.
- K20. Unit tests exist only for `Policy` (lockout and fingerprint rules) and have never run. `Aead`, `Base32` and the PIN and recovery flow still have none.
