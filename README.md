<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/bato-banner-dark.png">
    <img src="brand/bato-banner.png" alt="Bato. Your business has things to say. Bato gets them out. Ideation, creation and distribution on one road." width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/mrsoundmind/bato-download/releases/latest/download/Bato-0.1.0-mac.dmg"><img alt="Download for Mac" src="https://img.shields.io/badge/Download_for_Mac-Apple_silicon-007aff?style=for-the-badge&logo=apple&logoColor=white" height="44"></a>
  &nbsp;
  <a href="https://github.com/mrsoundmind/bato-download/releases/latest/download/Bato_0.1.0_x64-setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download_for_Windows-10_and_11-007aff?style=for-the-badge&logo=windows&logoColor=white" height="44"></a>
  &nbsp;
  <a href="https://github.com/mrsoundmind/bato-download/releases/latest/download/Bato-linux-amd64.deb"><img alt="Download for Linux" src="https://img.shields.io/badge/Download_for_Linux-x86__64-007aff?style=for-the-badge&logo=linux&logoColor=white" height="44"></a>
</p>

<p align="center">
  <sub>Runs on your own computer, with your own Claude Code subscription. <a href="#install">How to install</a> · <a href="https://github.com/mrsoundmind/bato-download/releases/latest">All downloads</a></sub>
</p>

<p align="center">
  <img src="screenshots/home.png" alt="Bato home: projects and their threads on the left, templates and the ask box on the right" width="100%">
</p>

---

## What Bato is

Bato is a team of AI specialists for a small business. It does three things, in order:

1. **Ideation: what to say.** Bato reads your website, your files and the replies you get, asks only what it could not find, and spots the moments worth saying something about.
2. **Creation: the team makes it.** You talk to one person, **Maya**. She hands each piece to the right specialist: emails, social posts, images, charts, PDFs, price sheets and proposals.
3. **Distribution: it goes out on your yes.** Everything waits in **Needs you**. Approve it or send it back with a note. It goes out by email and on social, and replies come back to the team.

> **Nothing goes out until you say yes.** Your business stays on your computer.

## Install

**In short:** download, open, get past the "unsigned app" warning once, sign in to Claude Code.

### 1. Download

| Computer | Download |
|---|---|
| **Mac** with Apple silicon (M1 or newer) | [**Bato-0.1.0-mac.dmg**](https://github.com/mrsoundmind/bato-download/releases/latest/download/Bato-0.1.0-mac.dmg) |
| **Windows** 10 or 11, 64-bit | [**Bato_0.1.0_x64-setup.exe**](https://github.com/mrsoundmind/bato-download/releases/latest/download/Bato_0.1.0_x64-setup.exe) |
| **Linux** x86_64 (Ubuntu 22.04 or newer) | [**Bato-linux-amd64.deb**](https://github.com/mrsoundmind/bato-download/releases/latest/download/Bato-linux-amd64.deb) |

Intel Macs are not supported yet. Every version is on the [Releases page](https://github.com/mrsoundmind/bato-download/releases). The file names stay the same from version to version, so these links always give the newest one.

> **Early version (0.1.2).** Bato checks every figure it writes against your facts, and before you approve a draft it lists the lines it could not match to them. It can still miss one. Before you send or publish anything, read every number, date and claim and check it against what you know.

### 2. Install

**Mac**

1. Open `Bato-0.1.0-mac.dmg` and drag **Bato** into **Applications**.
2. Open Bato from Applications. The app is not signed with an Apple developer ID yet, so macOS warns you the first time. Close the warning.
3. Open **System Settings**, then **Privacy & Security**, scroll down and choose **Open Anyway** next to Bato. Confirm with **Open**.
4. If macOS says Bato "is damaged", run this once in Terminal, then open Bato again:

   ```bash
   xattr -cr /Applications/Bato.app
   ```

**Windows**

1. Run `Bato_0.1.0_x64-setup.exe`.
2. The installer is not code-signed yet, so Windows SmartScreen may show a blue box. Choose **More info**, then **Run anyway**.
3. Follow the installer, then open Bato from the Start menu.

**Linux**

1. Install the .deb with `sudo apt install ./Bato-linux-amd64.deb` and open Bato from your apps.
2. The app window needs WebKitGTK 4.1, which Ubuntu 22.04 and newer already have.

### 3. Connect your coding subscription

Bato writes through a coding subscription on the same computer, so there is no API key to pay for. Claude Code works best; OpenAI Codex and Gemini CLI are in beta. Install [Claude Code](https://docs.claude.com/en/docs/claude-code/setup), run `claude` once in a terminal and sign in. Bato finds it on its own.

### 4. First run

Bato starts its own database the first time, which takes a few seconds. A short welcome story and a guided tour of Home follow. Tell Bato about your business (a website or a few lines), and the team gets to work.

Your data lives in `~/Library/Application Support/app.bato.desktop/` on a Mac, `%APPDATA%\app.bato.desktop\` on Windows and `~/.local/share/app.bato.desktop/` on Linux. Updating Bato backs the database up first.

## A look inside

<p>
  <img src="screenshots/welcome.png" alt="The welcome story" width="49%">
  <img src="screenshots/brain.png" alt="The Brain: what the team knows about the business" width="49%">
</p>

<img src="screenshots/thread.png" alt="A person's thread inside a project, with a send plan to approve" width="100%">

<p>
  <img src="screenshots/needs-you.png" alt="Needs you: everything waiting on your yes" width="49%">
  <img src="screenshots/replies.png" alt="Replies to answer, each with a drafted answer from the team" width="49%">
</p>

<img src="screenshots/home-dark.png" alt="Bato home in dark mode" width="100%">

<p align="center">
  <img src="screenshots/phone-home.png" alt="Bato home on a phone" width="30%">
  <img src="screenshots/phone-needs-you.png" alt="Needs you on a phone" width="30%">
  <img src="screenshots/phone-thread.png" alt="Approving a send plan on a phone" width="30%">
</p>

## Help

Something not working? [Open an issue](https://github.com/mrsoundmind/bato-download/issues) with what you did and what you saw. On a Mac the log is at `~/Library/Logs/app.bato.desktop/bato.log`; on Windows at `%LOCALAPPDATA%\app.bato.desktop\logs\bato.log`; on Linux at `~/.local/share/app.bato.desktop/logs/bato.log`.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/bato-wordmark-dark.png">
    <img src="brand/bato-wordmark.png" alt="Bato" width="150">
  </picture>
  <br>
  <sub><b>Bato</b> is Nepali for road. The road runs the whole way, from the idea to the people it reaches.</sub>
</p>
