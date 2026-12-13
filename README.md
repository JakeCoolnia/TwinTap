<p align="center">
  <img src="docs/banner.svg" alt="TwinTap for Windows: a clean, fast auto clicker" width="100%">
</p>

<p align="center">
  <a href="https://github.com/JakeCoolnia/TwinTap/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/JakeCoolnia/TwinTap?style=for-the-badge&color=5865f2&label=Latest"></a>
  <a href="https://github.com/JakeCoolnia/TwinTap/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/JakeCoolnia/TwinTap/total?style=for-the-badge&color=a5b4fc&labelColor=1d2333&label=Downloads"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows11&logoColor=white">
  <a href="LICENSE"><img alt="Licence: GPL-3.0" src="https://img.shields.io/badge/Licence-GPL--3.0-4caf50?style=for-the-badge"></a>
  <a href="https://github.com/JakeCoolnia/TwinTap-source"><img alt="Source code" src="https://img.shields.io/badge/Source-Open-1d2333?style=for-the-badge&logo=github"></a>
</p>

<p align="center">
  <b>TwinTap</b> is a free auto clicker for Windows. Set how fast it clicks, which mouse button it uses and where it clicks,<br>
  then start and stop it from any program with a hotkey. One small program, with nothing to install.
</p>

<p align="center">
  <a href="https://github.com/JakeCoolnia/TwinTap/releases/latest/download/TwinTap.exe"><img alt="Download TwinTap for Windows" src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20%20Download%20for%20Windows-5865f2?style=for-the-badge"></a>
</p>

<p align="center">
  <img src="screenshots/main.png" alt="The TwinTap window" width="440">
</p>

> [!NOTE]
> TwinTap is a single program of about 60 KB. There's no installer, and it never writes files to your PC.

---

## 📑 Contents

- **[Highlights](#-highlights)**
- **[Get started](#-get-started)**
- **[A tour of TwinTap](#-a-tour-of-twintap)**: [Setting it up](#️-setting-it-up) · [Under the hood](#️-under-the-hood)
- **[Privacy and security](#️-privacy-and-security)**
- **[FAQ](#-faq)**
- **[Licence and source code](#-licence-and-source-code)** · **[Fair use](#️-fair-use)**

---

## ✨ Highlights

<table>
  <tr>
    <td align="center" width="50%">⏱️ <b>Any speed</b><br><sub>From one click every 99 hours to one every millisecond</sub></td>
    <td align="center" width="50%">🖱️ <b>Any button</b><br><sub>Left, right or middle, single or double clicks</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%">🎯 <b>Click anywhere</b><br><sub>Where the mouse is, or at a fixed spot you pick</sub></td>
    <td align="center" width="50%">⌨️ <b>Hotkey from anywhere</b><br><sub>Start and stop from any program. F6, or any key you like</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%">🔁 <b>Until stopped or a set count</b><br><sub>Click forever, or exactly as many times as you choose</sub></td>
    <td align="center" width="50%">🪶 <b>Tiny and portable</b><br><sub>One 60 KB program. No installer, runs from anywhere</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%">🔄 <b>Updates itself</b><br><sub>Installs quietly when you close it, checked against its checksum first</sub></td>
    <td align="center" width="50%">📏 <b>Steady timing</b><br><sub>Clicks stay on schedule over long runs, even minimised</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2">♿ <b>Keyboard and screen readers</b><br><sub>Every control works from the keyboard and has a name</sub></td>
  </tr>
</table>

Plus optional random timing so clicks aren't perfectly even, a live click count, and a dark, rounded design that stays sharp on high-DPI screens.

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## 💻 Get started

1. Download **[`TwinTap.exe`](https://github.com/JakeCoolnia/TwinTap/releases/latest/download/TwinTap.exe)** from the [latest release](https://github.com/JakeCoolnia/TwinTap/releases/latest).
2. Put it anywhere you like, such as your Desktop, Documents or a USB stick. There's no installer.
3. Double-click it. If Windows says **"Windows protected your PC"**, click **More info → Run anyway**.
4. Set the speed, button and position, then press **Start** or your hotkey (**F6**).

**Requirements:** Windows 10 or 11. Nothing else: TwinTap uses the .NET Framework that comes with Windows. To update itself, it needs to sit in a folder you can save files in (not Program Files).

Found a bug or have an idea? [Open an issue](https://github.com/JakeCoolnia/TwinTap/issues).

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## 🧭 A tour of TwinTap

Everything is on one screen, top to bottom. Click a part below to see what it does.

### 🖱️ Setting it up

<details>
<summary><b>⏱️ Click interval</b>: how often it clicks</summary>

<br>

- Type the time between clicks in **hours**, **minutes**, **seconds** and **milliseconds**, from 1 ms up to 99 hours.
- **Random ± ms** varies each gap by up to that many milliseconds, so the clicks aren't perfectly even.
</details>

<details>
<summary><b>🖱️ Click options</b>: which button, single or double</summary>

<br>

- **Mouse button:** Left, Right or Middle.
- **Click type:** Single or Double. Both presses of a double click are sent together, so they can't be split up.
</details>

<details>
<summary><b>🔁 Repeat</b>: until you stop it, or a set number of clicks</summary>

<br>

- **Until stopped** keeps clicking until you press **Stop** or the hotkey.
- **Fixed count** clicks exactly as many times as you choose, then stops by itself.
- The status at the bottom shows a live count of the clicks so far.
</details>

<details>
<summary><b>🎯 Cursor position</b>: where the mouse is, or a fixed spot</summary>

<br>

- **Cursor** clicks wherever the mouse is.
- **Fixed spot** moves the mouse to the same place for every click. Press **Pick** and click anywhere on the screen to set it, or type the **X** and **Y**.

<img src="screenshots/configured.png" alt="TwinTap set to double right-clicks, 500 times, at a fixed spot" width="100%">
</details>

<details>
<summary><b>⌨️ Start/stop hotkey</b>: works in any program</summary>

<br>

- Press the hotkey to start or stop while you're in another program. It's **F6** to begin with.
- To change it, click the hotkey button and press any key.
- If another program already uses that key, TwinTap tells you, so you can pick another.

<img src="screenshots/hotkey.png" alt="Choosing a new start/stop hotkey" width="100%">
</details>

### ⚙️ Under the hood

<details>
<summary><b>⚙️ How clicking works</b>: why the timing stays steady</summary>

<br>

- Clicks are sent from a background thread with Windows' `SendInput`, one call per click.
- The timing is measured against a precise clock, with Windows' timer set to 1 ms while clicks are under a second apart, so long runs don't drift. Slower clicking leaves the timer alone to save battery.
- While clicking, TwinTap asks Windows 11 not to slow it down, so fast clicking keeps its pace while minimised.
- If a click is late, the next one isn't rushed to catch up.
- Pressing the hotkey very quickly can never start two sets of clicks at once.
- TwinTap is DPI-aware, so a fixed spot is in real screen pixels.
</details>

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## 🛡️ Privacy and security

**The short version:** TwinTap never writes files to your PC and has no account, ads or tracking. The only thing it does online is ask GitHub whether there's a new version.

### 🔌 The big picture

```mermaid
flowchart LR
  subgraph PC["💻 Your PC"]
    App["🖱️ TwinTap.exe"] -->|"clicks"| Win["🪟 The program you're clicking in"]
  end
  App -.->|"update check"| GH["🐙 GitHub Releases"]
```

### 🌐 What TwinTap connects to

| Service | Why | When |
|---|---|---|
| GitHub | Checking for and downloading updates | When TwinTap starts, every 4 hours while it's open, and when you click the version number |

That's all. Every request gives up after 20 seconds, so a stuck connection can't hang it.

### 💾 What it saves

Nothing. TwinTap never writes settings or other files, so it starts with the default settings each time. The only files it ever writes are during an update, next to itself, and it tidies those up the next time it starts.

### 🔄 How updates work

Updates install themselves, with nothing to click.

1. When it starts, and every 4 hours while it's open, TwinTap asks GitHub for the latest release.
2. If it's newer, TwinTap quietly downloads the new `TwinTap.exe` next to itself. Clicking carries on as normal.
3. The download must be a Windows program and match the release's **`TwinTap.exe.sha256`** checksum, or it's deleted. A release without a checksum is never used.
4. When you close TwinTap, the download is checked again and takes the old version's place, so the next time you open it, it's up to date. It never restarts by itself.

Want the new version straight away? Click **Restart to update** in the title bar once it appears.

If an update can't be installed (for example, TwinTap's folder isn't writable, such as Program Files), there's no pop-up: an **Update to vX.Y.Z** button appears, and clicking it explains what to do. Copies on 1.0.1 or older still ask once, the old way, to get 1.0.2.

### 🔍 Check it yourself

- The full source, one C# file, is public at **[TwinTap-source](https://github.com/JakeCoolnia/TwinTap-source)**, so you can read it and build it yourself with the compiler that comes with Windows.
- Download TwinTap only from the [releases page](https://github.com/JakeCoolnia/TwinTap/releases/latest). Each release has a `TwinTap.exe.sha256` file with its fingerprint, which is also shown next to each file. To check your download, run this in PowerShell in the folder you downloaded to and check that the two match:

  ```powershell
  Get-FileHash TwinTap.exe
  ```

  Upper or lower case doesn't matter. If they don't match, don't run the file.

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## ❓ FAQ

<details>
<summary><b>Why does Windows warn me about it?</b></summary>

TwinTap isn't code-signed yet, so Windows treats it as coming from an unknown publisher. Click **More info → Run anyway**. You can [check the file's fingerprint](#-check-it-yourself) first.
</details>

<details>
<summary><b>Does it remember my settings?</b></summary>

No, on purpose. TwinTap never writes files, so it starts with the default settings each time.
</details>

<details>
<summary><b>Clicks don't register in one program.</b></summary>

If that program runs as administrator, run TwinTap as administrator too. Windows blocks clicks from normal programs into admin ones.
</details>

<details>
<summary><b>How fast can it really click?</b></summary>

Down to one click every millisecond. TwinTap keeps that pace while minimised, but how many clicks a program can take in depends on the program.
</details>

<details>
<summary><b>Can I use it in games?</b></summary>

Many online games and some websites ban automated clicking. Check their rules first. See [Fair use](#️-fair-use).
</details>

<details>
<summary><b>How do I remove it?</b></summary>

Delete `TwinTap.exe`. It doesn't install anything or leave settings behind.
</details>

<details>
<summary><b>Does it cost anything?</b></summary>

No. TwinTap is free and open source under the GPL-3.0 licence.
</details>

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

---

## 📜 Licence and source code

TwinTap is free software, licensed under the [GNU General Public License v3.0 or later](LICENSE). You're free to use, study, share and change it, as long as any version you share stays under the same licence with its source code available. It comes with no warranty.

The full source is at **[JakeCoolnia/TwinTap-source](https://github.com/JakeCoolnia/TwinTap-source)**.

---

## ⚖️ Fair use

Many online games and some websites ban automated clicking, and using an auto clicker there can get your account banned. Check the rules before you use TwinTap with them. You're responsible for how you use it.

<p align="right"><sub><a href="#-contents">↑ Back to contents</a></sub></p>

<p align="center"><sub>Made by <a href="https://jclabs.pages.dev/">JC Labs</a> for anyone tired of clicking. · <a href="https://jclabs.pages.dev/twintap/">Website</a></sub></p>
