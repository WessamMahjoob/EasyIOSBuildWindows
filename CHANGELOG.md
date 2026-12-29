# Changelog

## v0.2 — 2026-12-30

- **Updates card**: checks this tool, xtool, Swift, the Linux packages, WSL and the iOS SDK, with one-click updates and *Update all*.
- xtool older than 1.26 is now a setup step to fix: it can't sign apps any more.
- Installing on a newly added iPhone waits and retries while Apple registers it. Clearer hints for sign-in identity errors.
- **Swift packages**: packages referenced by the Xcode project (Firebase 13+, AppLovin MAX, Facebook, …) are resolved with SwiftPM and linked. Firebase uses the official prebuilt `Firebase.zip`. Packages that need their Swift/ObjC source compiled are reported, not built.
- **.xcframework plugins** in the export use the device slice (before, the simulator one could be embedded) and win over an older loose `.a` with the same name.
- ObjC files that need clang modules are retried with them.
- Resource bundles inside static frameworks are copied to the app.
- Read-only SDK files no longer break signing with xtool 1.25+ (*Permission denied*).

## v0.1 — 2026-12-09

First release of **Easy iOS Build (Windows)**.

- One-click **Build & Run**: Unity export → WSL compile (clang + ld64.lld) → sign + install + launch with xtool.
- **Guided setup in strict order**: 17 checks with fix buttons (WSL + Ubuntu, Linux packages, Swift, xtool, iOS SDK from Xcode.xip, Apple ID, Apple Devices app, WSL↔iPhone link, iPhone). Later steps wait until earlier ones pass.
- **Unity 6.6 export support** (zlib-unity, UnityRuntime.framework, new libil2cpp folders) while still handling older layouts.
- **CocoaPods optional**, without Ruby or a Mac (LevelPlay / ad SDKs tested).
- New dark UI: device card, status banner, progress card, option switches, Reinstall / Device log / Build folder / Re-check, collapsible Setup and Log.
- **Settings**: bundle id, iPhone, folders, WSL distro, certificate revoke, Apple ID **Sign out**.
- Standalone: no Odin, no packages; settings in `ProjectSettings/EasyIOSBuild.asset`; shell scripts embedded in the assembly.
- Fixes: iPhone listed twice (USB + Wi-Fi) breaking xtool, certificate-revoke prompt read as success, swiftly `--post-install-file` removal, terminal windows restarting after sign-in.
