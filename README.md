<p align="center">
  <img src="banner.png" alt="Ghostfreeze" width="720">
</p>

<p align="center">
  <b>Freeze background apps when you play. Pick your games, flip the switch, done.</b><br>
  <a href="README.id.md">Bahasa Indonesia</a> · <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-latest_release-7fd6ff?style=for-the-badge&labelColor=0e141c" alt="Download"></a>
</p>

---

## What is Ghostfreeze?

A KernelSU / APatch / Magisk module that **freezes apps instead of letting them run in the background**. A frozen app uses no CPU and keeps its state, so it resumes instantly when you open it again.

Pick the games you care about. When you open one, Ghostfreeze automatically freezes every other running user app, and thaws them again when you leave the game.

## How to use (super easy)

**Think of it like this:** your phone is a house, and your apps are people chatting noisily in the back. When you play a game you need quiet. **Ghostfreeze tells them to go to sleep** while you play, then **wakes them up** when you're done. Your game runs smoother and nothing fights it for power.

You only need these 5 steps, **just once**:

**1. Download**
[**Tap here to download**](../../releases/latest), then get the `Ghostfreeze-vX.X.zip` file. Don't open or unzip it.

**2. Install**
Open **KernelSU** → tap **Modules** → tap the **+** button (install from storage) → pick the zip → wait until it finishes → tap **Reboot**.

**3. Open Ghostfreeze**
After your phone starts: **KernelSU → Modules → find Ghostfreeze** → tap the **WebUI** button on its card (the little window-like icon). The Ghostfreeze page opens.

**4. Turn it on**
There is a **switch** in the top-right corner. Tap it until it turns **blue** and says **ON**. Under the word "Ghostfreeze" it should say **● daemon running**.

**5. Pick your game**
Tap the **Game** tab, find the game you play, and **slide its switch until it is blue**. Done!

### What happens when I play?

- **Open your game** → all other apps automatically go "to sleep".
- **Leave the game** → everything wakes up as normal.

You don't need to tap anything else. It all runs by itself.

### An app that must never sleep? (like music)

Tap the **Exception** tab, find the app, and slide its switch to blue. That app is **never frozen**.

### Common questions

- **Why doesn't WhatsApp ring while I play?** Because it's asleep. Its messages arrive after you leave the game.
- **Nothing happens?** Check two things: the top-right switch is **blue**, and it says **● daemon running**. If it still doesn't work, **reboot** and check again.
- **An app acts weird after waking up?** Add it to the **Exception** tab.
- **Want to stop using it?** Turn the top-right switch off, or disable the module in KernelSU.
- **Want to change the language?** Tap the settings icon (gear) at the top right, then pick **Language**: Auto, Indonesia or English.
- **Confused by Settings?** Leave it as is. The defaults are fine.
- **Something broke?** Open **Settings (gear icon) → Copy report** and send it to me on Telegram or in the Issues tab.

> Using **Magisk** or **APatch**? Installing works the same way (Modules → install from storage → reboot). Magisk has no built-in WebUI, so open it with the **MMRL** app.

## What it looks like

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="ss-game.png" width="240"><br><b>Game</b><br>Add the games you want.</td>
    <td align="center" width="50%"><img src="ss-freeze.png" width="240"><br><b>Freeze</b><br>Add the apps you want frozen while you play.</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="ss-except.png" width="240"><br><b>Exception</b><br>Pick the apps that should keep running while you play.</td>
    <td align="center" width="50%"><img src="ss-settings.png" width="240"><br><b>Language and settings</b><br>Change the language with the settings icon (gear) at the top right, then pick Language: Auto, Indonesia or English.</td>
  </tr>
</table>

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

---

<p align="center">
  <b>Done reading? Just download </b><br><br>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-latest_release-7fd6ff?style=for-the-badge&labelColor=0e141c" alt="Download"></a>
</p>
