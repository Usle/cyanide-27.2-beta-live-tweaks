# Cyanide 2.0.27 - Activate iGG through installd

Overlay for [kolbicz/Cyanide-terminus](https://github.com/kolbicz/Cyanide-terminus) Beta 8 (`e0576d6`).

It adds full Terminus RemoteCall and live tweak support for the iOS 27.2 beta builds `24B5084k`, `24B5089g`, `24B5099f` and `24B5110a` on 34 iPhone models (iPhone 12 to iPhone 19, 136 pairs). Allproc and PID-hash anchors come from the pinned Ping-2o/ios-offsets-db kernelcache data. The live layout resolver still proves the process, task and thread fields at run time.

Version 2.0.27 registers iGG through installd:

- **Activate iGG through installd**: on iOS 27, lsd accepts app registration only from a client with `com.apple.private.coreservices.can-register-install-results`, and only `installd` holds it. Cyanide opens its one named Duo session on `installd` instead of spawning a helper in SpringBoard.
- **Containerized registration**: Cyanide creates the app data container when `installd` allows it, sends a flat array holding only the app dictionary to `registerContainerizedApplicationWithInfoDictionaries:operationUUID:requestContext:saveObserver:registrationError:`, treats a nil `NSError` as success and confirms the `LSApplicationProxy` record before success. If `installd` refuses, the alert and log show the exact error.
- **Open iGG needs no remote session**: it runs in Cyanide's own process and works after Activate iGG.
- **One Duo session per run**: run Activate iGG before any other remote tool in the same Cyanide run, or close and reopen Cyanide first.
- Gravity Lite is unchanged from 2.0.26.

Version 2.0.26 gives iGG more permissions and adds app injection:

- **60 iGG entitlements**: the iGG app binary keeps its 40 original keys and adds container, LaunchServices, MobileInstallation, launch, developer-mode and library-validation keys. CoreTrust signing embeds the merged XML entitlements list, removes the DER entitlements blob and updates the entitlements hash in both CodeDirectories.
- **Inject iGG into App**: pick a user app. Cyanide opens it, writes its bundle entry in `config.plist`, attaches a named Duo session for that app, grants sandbox extensions for the iGG prefix, `/var/jb`, the iGG data folder and the Decrypted folder, and dlopens the signed iGGLoader.dylib into it. If the loader fails, Cyanide tries iGameGod.framework directly.
- **Real folders are handled**: if `/var/mobile/Library/iGameGod` or `/var/mobile/Documents/Decrypted` is a real folder instead of a link into the prefix, Cyanide writes the config there too and grants the resolved real paths.
- **One Duo session per run**: Inject iGG uses the only Duo target session in the current Cyanide run. Run it before any SpringBoard tool, or close and reopen Cyanide first.
- Activate iGG still needs its registration helper to spawn. Injection does not use the iGG app icon or helper.
- Gravity Lite is unchanged from 2.0.25.

Version 2.0.25 fixes the Activate iGG hang:

- **No false registration success**: Activate iGG no longer treats SpringBoard's `applicationIsInstalled:` reply as proof that iGG is registered. On iOS 27 SpringBoard's legacy registration and database rebuild return 0 for iGG, so the old fallback reported success and stored the activated flag.
- **No blocking open**: the old open step called `openApplicationWithBundleID:` on SpringBoard's main thread up to 25 times. For an app LaunchServices never registered that holds SpringBoard for about 50 s, trips the Duo hold limit (45 s) and leaves the action lock held ("Running - stay here until complete"). Cyanide now opens iGG from its own process on a separate thread with a 4 second wait.
- **Helper is the only registration path**: if the helper cannot start, Activate iGG fails fast with the exact error and releases the action lock. The activated flag is set only after the helper reports OK, and the old flag value is ignored, so Open iGG asks for a new activation.
- Gravity Lite is unchanged from 2.0.24 (same as 2.0.23).

Version 2.0.24 fixes the Activate iGG restart:

- **No sandbox label write**: Activate iGG no longer writes Cyanide's own sandbox label slot (`label + off_label_l_perpolicy_sandbox`) with Terminus KRW. XNU allocates MAC labels from the read-only "MAC Labels" zone (`ZC_READONLY`, changed only through `zalloc_ro_update_field`), and on iOS 27 the KRW store is done by the kernel itself (socket carrier), so the store to the read-only label page panics. The local helper spawn from Cyanide is disabled, and `terminus_sbx_spawn_process` fails closed without any kernel write.
- **SpringBoard helper spawn**: SpringBoard now gets the `com.apple.sandbox.executable` extension class for the helper file and the prefix `tmp` folder, in addition to the read-write grants. If SpringBoard still cannot start the helper, the alert shows the exact `posix_spawn` return code.
- **Activity log**: the `igg_sign.m` lines (`[IGG]` and `[SBX-T]`) are now mirrored into the in-app Activity log.
- Gravity Lite 2.0.23 is unchanged.

Version 2.0.23 changed Gravity Lite and the Open iGG guard:

- **Shake start**: Activate now only arms Gravity Lite. The icons stay in place and tappable until a home screen shake starts the fall. The shake detector uses the 120 Hz motion feed with a 1.5 g double-hit or 2.6 g spike threshold.
- **Tappable falling icons**: the live overlay is interactive and sits inside the icon list's scroll view, so taps open apps while the icons move.
- **Page swipe sync**: a 0.12 s poll moves gravity to the new current page after a swipe, puts the old page icons back and keeps the dock group on.
- **Faster physics**: the fall runs at the display refresh rate with the 120 Hz motion feed.
- **Open iGG guard**: Open iGG reopens the app registered by Activate iGG on this boot instead of launching a second copy.
- Chinese strings and the Gravity Lite description are updated.

Version 2.0.22 gives the app a hacker-style terminal look:

- **Global terminal palette**: near-black green backgrounds, dark green panels, neon green and cyan accents, pale green text and green-gray dividers. A new `CyanideTheme` module maps UIKit semantic colors and system tints so every screen, cell, alert and control uses the same palette.
- **Opaque dark chrome**: navigation and tab bars use opaque dark green backgrounds, neon edges and monospace titles. Tabs use terminal-style symbols, including a CPU for Home and tools for Settings.
- **Home screen restyle**: the hero card has a dark green-to-cyan gradient, a scan-grid backdrop, a neon border and the prompt `root@cyanide:~# tweaks --live`. Cards use dark panels with thin accent borders and glow, square icon tiles, monospace labels, `>` section headers and a faint grid behind the cards.
- **Log and Launch screens**: the Log screen has a darker background, a bordered dark banner and brighter cyan and green step and success colors. The app is locked to dark mode, so the Launch screen stays dark; in Xcode builds the LaunchScreen storyboard also shows a neon `CYANIDE` label with a dim `// SYSTEM INIT` line.

Version 2.0.21 made iGG signing self-contained and hardened registration:

- **No Security.framework signing**: RSA PKCS#1 v1.5 SHA-256 signing is now self-contained C code in `igg_coretrust.c`. It does not need Security.framework, SecKey or securityd, so a missing or late securityd service after reboot cannot break signing. The signing output is byte-identical to OpenSSL.
- **DER-sorted CMS certificates**: the iGG CMS and the helper CMS now put the four certificates in DER `SET OF` order.
- **Helper registration hardening**: the containerized dictionary omits `_LSBundlePlugins` and the unknown `BundleContainer` key. The copied app bundle gets uid/gid 33 and normal app permissions. The helper waits up to 15 seconds for the new bundle path and still tries legacy, URL and LaunchServices rebuild registration when the first call reports no error but no bundle appears. The direct SpringBoard fallback also tries a LaunchServices rebuild and checks `applicationIsInstalled:`.
- **Transactional installs and cleanup**: `.deb` installs restore the old files and old record on failure, remove old files only after the new payload commits, wait up to 45 seconds for the helper, and handle an orphan prefix, stale records without a prefix and pending iGG cleanup.
- **Sandbox slot cleanup**: the unused `procmgr_unsandbox` helper now uses the real `~0` empty sandbox slot and rejects raw 0.

Version 2.0.20 fixed the power-off and the post-reboot iGG failure:

- **Sandbox slot panic fix**: the local helper spawn from 2.0.19 wrote raw `0` into Cyanide's sandbox label slot. XNU uses raw `~0` (`MAC_LABEL_NULL_SLOT`) for an empty slot, and raw 0 decodes to a bogus policy pointer, so the next sandbox check panicked. Cyanide now writes the raw empty-slot sentinel, verifies the readback, and restores the old raw slot on every path, including failed spawns. An unexpected slot value is left unchanged and the SpringBoard spawn fallback runs instead.
- **Boot marker hardening**: Ephemeral Jailbreak now stores and flushes both the boot UUID and the boot time at install and before signing. The launch check purges stale records, prefix files and iGG aliases when the boot marker is missing or changed, so an interrupted activation cannot leave a half-signed prefix behind.
- **Signing retries**: Activate iGG makes core Mach-O files writable before signing, retries CoreTrust signing once, does not cache a failed RSA key creation, and retries RSA signing briefly. The failure text now includes the binary name and the signing sub-error.
- **Exact alert text**: the Activate iGG and Open iGG alerts show the failure message from Cyanide instead of a generic message.
- The 2.0.19 fixes remain: local helper `posix_spawn`, root helper re-run with the CoreTrust persona entitlement, MCM bundle and data containers, iOS 27 containerized LaunchServices registration with fallbacks, LaunchServices entitlements, and the 30-second helper wait.

Version 2.0.19 fixed iGG activation on stock iOS 27:

- **Helper spawn from Cyanide**: Cyanide clears its own sandbox label slot with Terminus KRW for one local `posix_spawn` call and restores the slot after the call. The helper is no longer blocked by SpringBoard's missing `process-exec` allowance. The SpringBoard spawn stays as a fallback.
- **Root helper and MCM containers**: the signed helper re-runs itself as root with the CoreTrust persona entitlement. It creates the `MCMAppContainer` bundle container and `MCMAppDataContainer` data container, copies the signed iGG bundle into the bundle container, and writes the container paths into the registration record.
- **iOS 27 LaunchServices registration**: the helper calls `registerContainerizedApplicationWithInfoDictionaries:operationUUID:requestContext:saveObserver:registrationError:`. It accepts a nil `registrationError` as success and checks the new bundle path with `LSApplicationProxy`. It falls back to legacy dictionary registration, `registerApplication:`, and a LaunchServices database rebuild.
- **Registration entitlements**: the helper signature now includes `com.apple.private.coreservices.lsaw`, `com.apple.private.coreservices.can-register-install-results`, and `com.apple.private.installcoordinationd.daemon`. Cyanide waits up to 30 seconds for the helper result.

Version 2.0.18 improved iGG signing and registration fallbacks:

- **Core Mach-O patching**: activation patches every core Mach-O file in the iGG package (the app, framework, `libloader`, `iGameGodLoader`, `iGSpoof` and `bfdecrypttweak`) before CoreTrust signing. No rootful boundary path remains in a signed core file, and each slice is patched once.
- **ChOma and fat-slice fixes**: the host CPU query uses the correct structure sizes and arm64e subtype mask. Fat signing picks the arm64e ABI v2 slice even when host detection fails, and the stream bounds and expand checks are fixed.
- **Helper launch and registration fallbacks**: SpringBoard gets the helper sandbox grants before the first spawn. Cyanide then tries a local `posix_spawn` from Cyanide if SpringBoard spawn fails, and registers iGG directly in SpringBoard with `registerApplicationDictionary:` if no helper result arrives.
- **Helper diagnostics and open retries**: the helper catches Objective-C exceptions from container and registration calls and puts the exception text in its result. Cyanide tries the SpringBoard open call up to ten times.

Version 2.0.17 improved the steps after entitlements:

- **Registration dictionary** now includes the `_LSBundlePlugins` key that TrollStore's proven uicache path always sets, even when the app has no PlugIns folder.
- **Registration diagnostics**: the helper reports whether `registerApplicationDictionary:` exists and what it returned when registration is refused or the fallback selector is missing.
- **Open check**: Cyanide checks the BOOL return value of SpringBoard's `openApplicationWithBundleID:` and retries it, so a failed open is not logged as success.

Version 2.0.16 fixed iGG activation after the 2.0.15 log showed the exact failure point:

- **Entitlements reading** now skips the 8-byte `CS_GenericBlob` header of the entitlements slot before it parses the plist XML. The old code passed the header bytes to `NSPropertyListSerialization`, so activation stopped at "Could not read the iGG app entitlements from its code signature." The log now prints the entitlement key count and the failed sub-step.
- **2.0.15 alias creation** temporarily changes the owner and mode of `/private/var` through the Terminus APFS inode helpers for the one symlink call, then restores and verifies the original owner and mode (the 2.0.15 log confirmed the aliases now succeed). Alias removal uses the same safe change and restore.
- **Helper launch** adds HOME, TMPDIR and PATH to the helper environment. If SpringBoard cannot start the helper, Cyanide grants SpringBoard read-write sandbox access to the helper and prefix tmp folder, then retries `posix_spawn` once.
- **Registration helper** reads its input plist into a mutable dictionary correctly and reports a refused `LSApplicationWorkspace` registration instead of writing OK.
- **CI build fix**: the bundled ChOma license file is named `LICENSE-ChOma` so Xcode does not produce two `LICENSE` resources for `Cyanide.app`.
- Version 2.0.14 added **Activate iGG** for the iOSGods iGG package from https://iosgods.com/igg in Settings → Ephemeral Jailbreak: it patches iGG's rootful paths (including the `/Library/Frameworks/` fallback) to the temporary prefix, CoreTrust-signs the app, framework, loader and other iGG Mach-O files that have a SHA256 CodeDirectory with the App Store CodeDirectory template and the embedded helper (bundled `otool` is skipped because it is SHA-1 only), creates safe `/private/var/jb` aliases to the prefix, registers `com.gamegod.igg` with SpringBoard, and opens the app. Clean alias removal deletes only symlinks that point at the Cyanide prefix.
- Tweak injection into other App Store apps is still not available: iOS 27 TXM/AMFI checks and app sandboxes block iGGLoader inside other apps. Load Installed Tweaks still tries `dlopen`/`CyanideTweakInit` in SpringBoard for standalone `.dylib` files.
- Includes the 2.0.13 changes: Fun Tweaks, Gravity Lite fixes for iOS 26+, Ephemeral Jailbreak `.deb` installs (including `data.tar.lzma` and the iGG package), and the Ephemeral Jailbreak workspace for iPhone 15 Pro (`iPhone16,1`) on the iOS 27.2 beta builds. The `.deb` inbox, package records and prefix are deleted by Cyanide's Reboot button before reboot, and on the first Cyanide launch after any other reboot (boot UUID and boot time check). No launch daemon is created and the sealed system volume is not changed. `.deb` files that use `data.tar.zst` are not supported.

`apply_overlay.py.b64` is the gzip and base64 form of the overlay script. The workflow decodes it, applies it to upstream Beta 8, which applies the 2.0.27 source delta with `git apply`; regenerates the support matrix; runs the layout, profile and localization tests; builds the unsigned arm64e IPA with `build.sh`; checks the IPA and publishes it on a `v*` tag release.

Status: the local build, overlay checks and IPA checks pass. On-device behavior is not tested on a physical iPhone or simulator: Activate iGG now registers through installd, and whether installd accepts the iGG record from the prefix path is unverified. Gravity Lite (2.0.23) is unchanged.
