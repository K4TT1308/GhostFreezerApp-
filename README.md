<p align="center">
  <img src="banner.png" alt="Ghostfreeze" width="720">
</p>

<p align="center">
  <b>Freeze background apps when you play. Pick your games, flip the switch, done.</b><br>
  <a href="README.id.md">🇮🇩 Bahasa Indonesia</a> · <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/⬇_Download-latest_release-7fd6ff?style=for-the-badge&labelColor=0e141c" alt="Download"></a>
</p>

---

## What is Ghostfreeze?

A KernelSU / APatch / Magisk module that **freezes apps instead of letting them run in the background**. A frozen app uses no CPU and keeps its state, so it resumes instantly when you open it again.

Pick the games you care about. When you open one, Ghostfreeze automatically freezes every other running user app, and thaws them again when you leave the game.

## Features

- 🎮 **Game mode**: open a game from your Game list and every other running user app is frozen automatically. Leave the game and they come back.
- ❄️ **Freeze list** (optional): apps that are frozen whenever they go to the background, with a short delay (default 3 s).
- 🛡️ **Exception list**: apps that are never frozen (music, navigation, …). It always wins.
- 🧩 **Protected apps**: launcher, keyboard, SystemUI, dialer, Play Services and root managers can never be frozen.
- 📱 **WebUI** with an automatic app list, search and an on/off toggle per app. No package names to type.
- 🌐 **Indonesian and English**, automatic from the system language or set manually.
- 🔘 **Action button** in the manager to turn the module on or off.
- 🪵 **Built-in log and bug report**: one tap to copy everything needed for an issue.

## Requirements

- Android 10 or newer
- **KernelSU** (WebUI built in), **APatch**, or **Magisk** (open the WebUI with [MMRL](https://github.com/MMRLApp/MMRL) / KsuWebUI, or use the CLI)

> Tested on KernelSU. APatch and Magisk should work but are not tested yet; reports are welcome.

## Install

1. [Download the latest zip](../../releases/latest).
2. Open your root manager → **Modules** → install from storage → pick the zip.
3. Reboot.
4. Open the module's **WebUI**, turn the main switch **on**, then choose your games in the **Game** tab.

## How it works

| Part | What it does |
|---|---|
| Detection | Reads the foreground app from the system event log (falls back to polling if that fails) |
| Freezing | `cgroup` freezer when the kernel supports it, otherwise `SIGSTOP` / `SIGCONT`; optional force-stop |
| Game mode | Freezes all running third-party apps (not system apps) except the Exception list |
| Ignored overlays | File pickers, share sheet, permission dialogs and Play Services pop-ups don't count as "leaving" an app |

## Settings

| Setting | Options |
|---|---|
| Language | Auto / Indonesia / English |
| Game mode | On / Off |
| Auto-freeze all apps in game mode | On / Off |
| Freeze delay | 0 – 10 s |
| Detection | Auto / Event / Poll |
| Freeze method | Auto / SIGSTOP / Force-stop |
| Log level | Off / Normal / Debug |

## Command line

```sh
su -c ghostfreeze status
su -c ghostfreeze add game <package>     # also: freeze, except
su -c ghostfreeze remove game <package>
su -c ghostfreeze enable | disable
su -c ghostfreeze report                 # paste this into a bug report
```

## Good to know

- Frozen apps **do not receive notifications** until you leave the game. Put apps that must stay alive in the Exception list.
- Without a cgroup freezer, `SIGSTOP` is used. A few apps may misbehave when frozen; please report them.
- Multi-user / work-profile apps are not handled yet.

## Reporting a bug

Open an issue and paste the output of **WebUI → Settings → Copy report** (or `su -c ghostfreeze report`). It includes the module version, device info, settings, your lists and the last log lines.

## Credits and license

Made by **SEiskyuiso**. Licensed under the [GPL-3.0](LICENSE).
