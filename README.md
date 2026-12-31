# Cyanide 2.0.12 - iOS 27.2 beta live tweaks, Fun Tweaks and Ephemeral Jailbreak

Overlay for [kolbicz/Cyanide-terminus](https://github.com/kolbicz/Cyanide-terminus) Beta 8 (`e0576d6`).

It adds full Terminus RemoteCall and live tweak support for the iOS 27.2 beta builds `24B5084k`, `24B5089g`, `24B5099f` and `24B5110a` on 34 iPhone models (iPhone 12 to iPhone 19, 136 pairs). Allproc and PID-hash anchors come from the pinned Ping-2o/ios-offsets-db kernelcache data. The live layout resolver still proves the process, task and thread fields at run time.

Version 2.0.12 adds:

- **Fun Tweaks** (Settings section, in-memory only): Icon Spin, Icon Wiggle, Icon Pulse, Dock Bounce, Vaporwave Glow and Confetti Rain, with Apply Fun Tweaks, Shake Screen and Stop Fun Tweaks buttons.
- **Gravity Lite fixes for iOS 26+**: the per-icon physics path uses the Bounce, Friction, Resistance, Spin resistance and Gravity strength sliders, solid collision boundaries, a screen-clipped overlay, and captures every visible home page.
- **Ephemeral Jailbreak** (Settings section, built for iPhone 15 Pro `iPhone16,1` on the iOS 27.2 beta builds): installs local `.deb` files into `/private/var/mobile/CyanideJailbreak/rootfs` with Terminus kernel read/write and sandbox tokens. The `.deb` inbox, package records and prefix are deleted by Cyanide's Reboot button before reboot, and on the first Cyanide launch after any other reboot (boot UUID check). No launch daemon is created and the sealed system volume is not changed. Load Installed Tweaks tries `dlopen`/`CyanideTweakInit` in SpringBoard for the current session only; unsigned dylibs can be refused by AMFI and code signing. `.deb` files that use `data.tar.zst` are not supported, and only self-contained `.dylib` files can load: standard `.deb` tweaks that need ElleKit or Substrate injection and `/var/jb` paths are not supported.

`apply_overlay.py.b64` is the gzip and base64 form of the overlay script. The workflow decodes it, applies it to upstream Beta 8, which applies the 2.0.12 source delta with `git apply`; regenerates the support matrix; runs the layout, profile and localization tests; builds the unsigned arm64e IPA with `build.sh`; checks the IPA and publishes it on a `v*` tag release.

Status: the local build and tests pass. On-device behavior is not tested on a physical iPhone.
