# Security report (design review, not a test)

Status: untested code. Nothing here is a security claim until it passes a test.

## What the code does

- PIN: 6 to 12 digits. PBKDF2-HMAC-SHA256, 600,000 rounds, random 16-byte salt, makes a key that wraps a random 256-bit vault key with AES-256-GCM. No PIN hash is stored; a correct PIN is proven by a successful decrypt. **Argon2id is not used.**
- Recovery key: 20 random bytes in Base32, SHA-256 turns it into a key that also wraps the vault key. Shown once. No server.
- Fingerprint: AES-GCM Keystore key (StrongBox when present) that needs a strong biometric for each use, `setInvalidatedByBiometricEnrollment(true)`, used through a `CryptoObject` of the platform `BiometricPrompt`. Wraps a second copy of the vault key.
- A check blob confirms the vault key is right before it is trusted.
- Auto-lock on leaving and on screen off. The key is overwritten with zeros when locking (best effort on the JVM).
- `FLAG_SECURE` on the main activity. No INTERNET permission. Android backup off.
- Notification swap reads only the package name, never the text.

## Known weaknesses and gaps

See `KNOWN_ISSUES.md` K4 to K10. In short: fingerprint after restart, no PIN after repeated fingerprint failures,
no fresh authentication for settings, clock-based lockout, no security history, no intrusion image, no disguise mode.

## Not protected against

A hostile or compromised OS, someone using an already unlocked phone, a user who shares the PIN, malware with accessibility access.
