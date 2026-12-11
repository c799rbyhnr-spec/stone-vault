# Stone Vault (Phase 1-2: spike and skeleton)

Private work-profile environment for Android. This stage proves the foundation on a real Pixel 9 Pro:
can Stone Vault create a work profile, become its Profile Owner, and open itself inside it?

Status: **written but never compiled or run.** Expect a few compile errors on the first build; send
them to me and they get fixed.

## Build

No Android Studio is needed.

### Route B: GitHub Actions (recommended)
1. Create a private GitHub repository and push this folder to it (`git init`, `git add .`, `git commit`, `git remote add origin ...`, `git push`).
2. Open the repository's **Actions** tab, open the latest `build` run, download `stonevault-debug-apk`.
3. Unzip it. The debug APK is signed with the standard debug key, so it installs as is.

### Route A: Termux (unverified)
```
bash tools/build-termux.sh
```
It stops with an explanation if no usable Android SDK exists on the phone.

## Run the spike on the phone
1. Install the APK and open **Stone Vault**.
2. Tap **Refresh** and note "Work profile creation allowed". If it says false, stop and copy the report.
3. Tap **1. Create private work profile** and accept Android's prompts.
4. Back in the main-profile app, tap **2. Open Vault instance**. The screen should say "Vault instance".
5. Tap **Copy report** in both instances and paste both back to me.

Nothing here deletes data, changes the bootloader or needs root. Remove the work profile any time in
Settings, then Passwords & accounts (or Accounts), then Work profile.

## Layout
See the feasibility report. Folders: `app/src/main/kotlin/com/stonevault/{admin,role,ui,util}`, `tools/`, `docs/`.

## No-Google check
`tools/check-no-google.sh` runs automatically before every `assemble` task and in CI.
