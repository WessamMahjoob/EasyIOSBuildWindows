# Changelog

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
