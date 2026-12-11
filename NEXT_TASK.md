# Next task

## Needed from the owner (blocking)

1. (Done) Icon image received and applied.
2. (Done) C1-C5 recorded as approved ("nou beginn"). Tell me if that reading is wrong.
3. Push the project to a private GitHub repository, let Actions build, send compiler errors if any.
4. Run the spike on the Pixel and paste both "Copy report" outputs. Run `getprop ro.build.version.sdk` in Termux.

## Work that can start without the owner

1. Fix compiler errors as soon as they arrive.
2. (Done in code) Visible strings renamed to Philosophy Quotes Daily.
3. Phase 5 rest: profile state monitoring, hand-off from Entry, cross-profile restrictions. App hiding and the setting are written, untested.
4. (Done in code) PIN after restart and after repeated fingerprint failures.
5. Add unit tests for `Aead`, `Base32` and the PIN and recovery flow so CI can run them.

Do not start Phase 6 before Phase 5 is tested.
