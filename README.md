# Cyanide 2.0.11 - iOS 27.2 beta live tweaks

Overlay for [kolbicz/Cyanide-terminus](https://github.com/kolbicz/Cyanide-terminus) Beta 8 (`e0576d6`).

It adds full Terminus RemoteCall and live tweak support for the iOS 27.2 beta builds `24B5084k`, `24B5089g`, `24B5099f` and `24B5110a` on 34 iPhone models (iPhone 12 to iPhone 19, 136 pairs). Allproc and PID-hash anchors come from the pinned Ping-2o/ios-offsets-db kernelcache data. The live layout resolver still proves the process, task and thread fields at run time.

`apply_overlay.py.b64` is the gzip and base64 form of the overlay script. The workflow decodes it, applies it to upstream Beta 8, regenerates the support matrix, runs the layout and profile tests, builds the unsigned arm64e IPA with `build.sh`, checks the IPA and publishes it on a `v*` tag release.

Status: builds and tests run in GitHub Actions. The tweak path is not yet tested on a physical device.
