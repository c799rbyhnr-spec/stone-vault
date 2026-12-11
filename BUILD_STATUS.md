# Build status

**No build has ever run.** No APK exists. The artifact `stonevault-debug-apk` does not exist yet.

## Pipeline (`.github/workflows/build.yml`)

Checkout, JDK 17, Android SDK, Gradle 8.9, SDK platform 35 and build-tools 35.0.0, source scan for Google dependencies,
`gradle :app:assembleDebug`, dependency-graph and merged-manifest scan, upload of the debug APK.

Missing compared with the master prompt: Android lint or project validation, unit tests (none exist), release build, signing, build reports.

## Executed checks

| Check | Result | Date |
| --- | --- | --- |
| `tools/check-no-google.sh --source-only` | Passed | 11 Dec 2026 |
| XML well-formedness of all resource and manifest files | Passed | 11 Dec 2026 |

Nothing else was run. Kotlin was not compiled.
