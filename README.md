# Cyanide 2.0.30 - Beta 12 base and iGG hardening

Overlay for [kolbicz/Cyanide-terminus](https://github.com/kolbicz/Cyanide-terminus) Beta 12 (`8106509`).

Version 2.0.30 uses the official Cyanide 2.0.14 Beta 12 app as its base and carries over all fork features:

- **Activate iGG and Inject iGG**: both find processes through the kernel process list, and Inject iGG also checks that the running app matches the chosen bundle ID.
- **LaunchServices check**: Activate iGG requires LaunchServices to confirm the app record before it reports success. Only the official iOSGods iGG 0.8.9.8 `.deb` is accepted, and other packages cannot replace its files.
- **iGG signing and loader hardening**: iGG signatures include the full SHA-256 CDHash, and iGG loader writes reject symlinks and world-writable folders.
- **Simplified Chinese**: iGG activation and injection messages have Chinese translations, and the complete Simplified Chinese localization is kept.
- **Gravity Lite** keeps its 2.0.27 behavior: shake the Home Screen to start gravity, icons stay tappable while they fall, and page swipes move gravity to the new page.
- **Dark terminal theme and Fun Tweaks** are kept on top of Beta 12.
- **Ephemeral Jailbreak workspace** is kept with the iGG tools.
- **Process sandbox fix** is kept.
- **Swift App Intents and Control Center reload**: the app's Swift Shortcuts actions and Control Center reload code are compiled and linked into the app instead of stubs.
- **Beta 12 features** come from the base: CC Toggles, Force 120 Hz, Clear Backgrounds, Hide Dock Background, Spotlight Dismiss, Circle Icons, Landscape Lock, Icon Layout Backup, Powercuff, dynamic device support for unlisted iOS 27 betas and builds, and more. See the [Beta 12 notes](https://github.com/kolbicz/Cyanide-terminus/releases/tag/beta-12).

Beta 12 is for iOS 27.0 to 27.2.1 only. Don't update to iOS 27.3 or newer. A tweak run can still crash or restart your device, so back up anything important first.

`apply_overlay.py.b64` is the gzip and base64 form of the overlay script. The workflow decodes it, applies the 2.0.30 source delta to upstream Beta 12 with `git apply`, regenerates the support matrix, runs the layout, profile and localization tests, builds the unsigned arm64e IPA with `build.sh`, checks the IPA and publishes it on a `v*` tag release.

Status: the local cross-build, overlay checks and IPA checks pass. On-device behavior is not tested on a physical device.
