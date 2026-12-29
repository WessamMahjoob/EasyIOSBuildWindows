# Easy iOS Build (Windows) · v0.2

**Build your Unity game for iPhone and run it on your own device — from Windows, with no Mac and no Xcode.**

One window in Unity. One button. It exports your project, compiles it in WSL, signs it with your Apple ID and launches it on the iPhone plugged into your PC.

<p align="center">
  <img src="docs/01-ready.png" width="380" alt="Easy iOS Build: ready to build">
  &nbsp;
  <img src="docs/03-building.png" width="380" alt="Easy iOS Build: building">
</p>

> **v0.2 — early release.** It works end to end on our machines (Unity 6.0 and 6.6, Windows 11, iPhone on iOS 26 and 27). Expect rough edges, and please report what breaks.

---

## What you need

- **Windows 10 or 11** (WSL 2 capable — the tool installs Ubuntu for you)
- **Unity 2021.2 or newer** with **iOS Build Support** installed (tested on Unity 6.6)
- **An iPhone and a USB cable**
- **An Apple ID.** A free one works. We recommend a **separate Apple ID just for building** (see [Signing in and out](#signing-in-and-out))
- **Apple's `Xcode.xip`** (free, from [developer.apple.com/download](https://developer.apple.com/download/all/?q=xcode)). The tool turns it into the iOS SDK. It's a one-time ~2–3 GB download — you don't install Xcode.
- **Apple Devices** app from the Microsoft Store (the tool links you to it)

## Install

1. Download **`EasyIOSBuild-v0.2.unitypackage`** from [Releases](../../releases).
2. In Unity: **Assets → Import Package → Custom Package…** and pick the file.
3. Open **Tools → Easy iOS Build**.

That's it: everything is one editor-only DLL in `Assets/EasyIOSBuild/Editor`. It never ships in your game. Settings are saved in `ProjectSettings/EasyIOSBuild.asset`.

## First-time setup (in order)

The window checks everything your PC needs and **only lets you do one step at a time**. The next step is red with a button; everything after it is grey and *waiting*. Press the button, wait for it to turn green, and the next step unlocks.

<p align="center"><img src="docs/02-setup-in-order.png" width="380" alt="Setup runs one step at a time"></p>

| # | Step | What you do |
|---|------|-------------|
| 1 | **Unity project** (iOS module, platform, Player settings, scenes, CocoaPods) | Press the fix buttons if any are red. *Fix settings* sets IL2CPP + device SDK. |
| 2 | **WSL 2 + Ubuntu** → **Install** | Accept the admin prompt. A window opens (it may be **behind Unity**): Ubuntu asks for a new **Linux username and password**. When you see the `name@pc:~$` prompt, type **`exit`** and press Enter. |
| 3 | **Linux packages** → **Install** | Wait. Installs `usbmuxd`, `libimobiledevice`, `rsync`, `zip`, etc. |
| 4 | **Swift toolchain (clang)** → **Install** | Wait a few minutes (a few hundred MB). This is the compiler that builds iOS code on Linux. |
| 5 | **xtool** → **Get latest** | Wait. |
| 6 | **iOS SDK** → **Choose Xcode.xip…** | Pick the `Xcode.xip` you downloaded. The SDK is extracted from it (takes a while). |
| 7 | **Apple ID** → **Sign in…** | A terminal opens. Type your Apple ID, password and 2FA code **there** (the tool never sees or stores them). |
| 8 | **Disk space / Pods download** | Just checks. |
| 9 | **Apple Devices app** → **Get it** | Install it from the Microsoft Store. |
| 10 | **WSL to iPhone link** → **Repair** | Accept the admin prompt. This lets Ubuntu talk to your iPhone through Windows. |
| 11 | **iPhone connected** | Plug the iPhone in **with a cable**, unlock it, tap **Trust**. Turn on **Developer Mode** if iOS asks (Settings → Privacy & Security → Developer Mode). |

When everything is green, the banner says **Ready to build**.

## Build & Run

Press **▶ Build & Run**. You'll see the progress card: **Export → Compile → Install → Launch**.

- The **first build** of a project takes a while (it compiles all of IL2CPP and downloads pods). Later builds are incremental and much faster.
- On a free Apple ID, the first install may ask to **trust the developer** on the phone: Settings → General → VPN & Device Management → your Apple ID → Trust.

### Options under the Build button

| Switch | What it does |
|--------|--------------|
| **CocoaPods** | Downloads and links iOS pods and Swift packages (ad SDKs like LevelPlay and AppLovin MAX, Firebase, Facebook, …). No Ruby, no Mac. Turn it off only if your project has no iOS pods — the tool tells you if it does. |
| **Dev build** | Unity development build (profiler, script debugging). |
| **Clean export** | Re-exports the Xcode project from scratch each build. Slower; use it if a build acts strange. |

### The tiles

| Tile | What it does |
|------|--------------|
| **Reinstall** | Puts the last build back on the iPhone without rebuilding (Alt-click to pick any `.ipa`). |
| **Device log** | Live log from your app on the iPhone, in a terminal. |
| **Build folder** | Opens the folder with the built `.ipa`. |
| **Re-check** | Runs all setup checks again. |

The **Log** card is collapsed by default. Open it to see every step; it opens by itself if a build fails. *Copy* puts the whole log on your clipboard (also saved to `Logs/iOSBuild.log`).

<p align="center"><img src="docs/04-log.png" width="380" alt="Log card"></p>

## Settings (⚙)

<p align="center"><img src="docs/05-settings.png" width="380" alt="Settings"></p>

- **Bundle id** — writes your iOS bundle id in Player Settings. Change it any time. Free Apple IDs can register only **10 new bundle ids per 7 days**, so don't change it too often.
- **iPhone** — pick the device if more than one is plugged in.
- **Xcode export / .ipa folder** — where the export and the `.ipa` go (relative to the project).
- **WSL distro** — leave empty to use the first Ubuntu.
- **Allow certificate revoke** — free Apple IDs may need to revoke an old development certificate to sign on this PC. Off: the build stops and explains. On: it revokes (other sideloaded apps signed with the old certificate stop opening until reinstalled).
- **Apple ID + Sign out** — shows who you're signed in as.

## Updates

The **Updates** card checks for new versions when you open the window (at most every 6 hours; **Check now** checks right away). Nothing is installed until you press **Update** or **Update all**.

| Item | What Update does |
|------|------------------|
| **Easy iOS Build** | Downloads the new package from the public repo, checks its SHA-256 and swaps in the new DLL. |
| **xtool** | Downloads the latest release, checks its SHA-256 and keeps the old one as `~/.local/bin/xtool.AppImage.previous`. You may need to sign in again. |
| **Swift toolchain** | Updates within the same version line (6.4.3 → 6.4.4), so it keeps matching your iOS SDK. |
| **Linux packages** | Upgrades only the packages this tool uses. |
| **WSL** | Runs `wsl --update` (admin prompt, WSL restarts). |
| **iOS SDK** | Warns when your iPhone runs a newer major iOS than the SDK; choose a newer `Xcode.xip`. |

Turn it off with **⚙ → Check for updates**.

## Signing in and out

**Sign in:** the **Apple ID** step opens a terminal running `xtool auth login`. Your password and 2FA code are typed only into that terminal and sent only to Apple.

**Sign out:** **⚙ → Sign out** (confirm the dialog). The Apple ID step turns red again so you can sign in with the same or another Apple ID.

**About the "MacBook Pro" in your Apple account:** Apple only lets Macs sign in for developer services, so xtool presents itself as a virtual Mac. That entry shows up in your Apple ID's device list. It's harmless and can't access anything. To remove it: **sign out in the tool first**, then remove it at [account.apple.com](https://account.apple.com) → Devices (the website works better than the iPhone screen). It comes back each time you sign in — which is why we recommend a **separate free Apple ID for building**. Your iPhone stays on your main Apple ID.

## Good to know

- **Free Apple ID limits:** apps expire after **7 days** (just Build & Run or Reinstall again), max **3 sideloaded apps** on the phone at once, **10 new bundle ids per week**.
- **USB only:** the iPhone must be on a cable; Wi-Fi alone isn't enough.
- **Bundle id prefix:** xtool installs your app as `XTL-<TeamID>.<your bundle id>` on free accounts. That's normal.
- **Nothing is stored:** no passwords, no tokens in the project. Your Apple session lives inside xtool in your Ubuntu.

## Troubleshooting

| You see | Do this |
|---------|---------|
| Stuck on WSL install | Look for the **Administrator: Windows PowerShell** window behind Unity. Create the Linux user, then type `exit`. |
| *Install stopped: xtool needs to revoke your certificate* | Turn on **⚙ → Allow certificate revoke** and build again (read what it means above). |
| *Turn on Developer Mode* | iPhone: Settings → Privacy & Security → Developer Mode → On, restart. |
| *Maximum number of apps* | Delete an old sideloaded app from the phone (free Apple IDs: 3 max). |
| App installs but won't open | Settings → General → VPN & Device Management → trust your Apple ID. |
| *xtool … can't sign apps any more* | Press **Get latest** on the xtool step, then sign in to your Apple ID again. |
| Anything else | Open **Log**, press **Copy**, and open an issue with it. |

## Credits — standing on the shoulders of

This tool would not exist without these projects. Thank you.

- **[xtool](https://github.com/xtool-org/xtool)** by Kabir Oberai and contributors — the heart of it all: turning `Xcode.xip` into an iOS SDK, Apple ID sign-in, code signing and installing/launching apps from Linux. Easy iOS Build is a Unity front-end around xtool. If this helps you, go star xtool.
- **[libimobiledevice](https://libimobiledevice.org)** and **usbmuxd** — talking to the iPhone from Linux.
- **[Swift](https://swift.org)** and **[swiftly](https://github.com/swiftlang/swiftly)** — the clang/LLVM toolchain that compiles iOS code on Linux.
- **[LLVM / lld](https://llvm.org)** — `ld64.lld`, the linker that makes Mach-O binaries without a Mac.
- **[WSL](https://learn.microsoft.com/windows/wsl/)** — Linux on Windows.
- **[CocoaPods](https://cocoapods.org)** — the specs CDN we resolve pods from (no Ruby needed).

## What's next

Coming up:

- Device log and crash reports inside the window
- Wireless installs after the first USB pairing
- Faster first builds (shared IL2CPP cache)
- More SDK coverage tests

## License

Free to use for your own projects. Not affiliated with Apple, Unity or the xtool project. *Apple, iPhone, Xcode and iOS are trademarks of Apple Inc.*
