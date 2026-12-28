<h1 align="center">Flow Music Automation: Batch music creation on Google Flow Music</h1>

<p align="center"><b>Paste a hundred prompts and the app generates the music on Google Flow Music across several accounts at once, saved neatly folder by folder.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-setup.exe"><img alt="Flow Music Automation: Download Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-arm64.dmg"><img alt="Flow Music Automation: Download Mac Apple Silicon" src="https://img.shields.io/badge/Download-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-intel.dmg"><img alt="Flow Music Automation: Download Mac Intel" src="https://img.shields.io/badge/Download-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/flow-music-automation/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/flow-music-automation/"><img alt="Flow Music Automation - Batch music creation on Google Flow Music" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Batch music creation on Google Flow Music (Lyria): paste a prompt list, queue tasks, run them in parallel across several accounts and save MP3, M4A or WAV to your computer.

**Full guide, screenshots and videos: [duckspace.net/en/flow-music-automation](https://duckspace.net/en/flow-music-automation/)**

---

## Get started

### Download

Open the latest release under **[Releases](https://github.com/duckmartians/Flow-Music-Automation/releases/latest)** and download the file that matches your computer:

| Your computer | Download | Notes |
|---|---|---|
| 🪟 **Windows 10 / 11 (64-bit)** | [`Flow-Music-Automation-setup.exe`](https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-setup.exe) | Installer |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4)** | [`Flow-Music-Automation-mac-arm64.dmg`](https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-arm64.dmg) | Macs from about late 2020 onward |
| 🍎 **Mac with Intel chip** | [`Flow-Music-Automation-mac-intel.dmg`](https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-intel.dmg) | Older Macs (before 2020) |

**Not sure which chip your Mac has?** Click the  menu at the top left → **About This Mac**:
- A **Chip** line saying "Apple M1 / M2 / M3…" → get the **arm64** build.
- A **Processor** line saying "Intel…" → get the **intel** build.

> The **Intel** build still runs on an Apple-chip Mac, just slower; the **arm64** build **won't open** on an Intel Mac. Pick the right one.

Besides the app, you need:

| You need | Notes |
|---|---|
| **Google Chrome** | The app opens Chrome so you can sign in to your Flow Music accounts |
| **Flow Music accounts** | One or more Google accounts that can use [flowmusic.app](https://www.flowmusic.app); songs are paid for with these accounts' credits |

### Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Open the **`Flow-Music-Automation-setup.exe`** you downloaded.
2. The installer is digitally signed by **DUCKMARTIANS**. If **"Windows protected your PC"** (SmartScreen) still appears for a brand-new version, check that the publisher shows DUCKMARTIANS, then click **More info** → **Run anyway**.
3. The installer runs on its own (no admin rights, no folder to pick) and opens the app when it finishes. Later, open **Flow Music Automation** from the **Start Menu** or the desktop shortcut.

</details>

<details open>
<summary><b>🍎 On macOS</b></summary>

1. Open the downloaded **`.dmg`** and **drag Flow Music Automation into the Applications folder**.
2. In **Applications**, **right-click** (or Control-click) **Flow Music Automation** → **Open** → click **Open** again in the dialog. *(The app is only ad-hoc signed, without an Apple Developer ID, so the **first** launch has to go this way; after that it opens normally.)*
3. If macOS says the app **"is damaged / can't be opened"**, or there is no Open button, open **Terminal** and paste:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Flow Music Automation.app"
   ```
   Then open the app again.

</details>

### First steps

1. **Add your Flow Music accounts** - Click Sign in with browser and sign in to Google in the Chrome window that opens; the app captures the session itself, so there is nothing to paste. Add as many accounts as you like.
2. **Paste prompts, split into tasks** - One prompt per line, or import a TXT / CSV / Excel file. Pick the model, threads and save mode, then Add to queue; line up as many tasks as you need.
3. **Press Run now** - Tasks run one after another; each prompt makes 1-2 tracks, saved in the task's own folder and numbered in prompt order.

[Watch the video tutorial](https://www.youtube.com/watch?v=nittyboAXuk)

---

## Features

Shown with sample data.

### Batch prompts, run in parallel

One prompt per line, or split by blank lines so a prompt can span several lines (JSON). Set **total threads** (1-20) and **threads per account** (1-12); the top bar shows how much is done and how long is left.

<img alt="Flow Music Automation: Batch prompts, run in parallel" src="docs/screenshots/en/create.webp" width="760">

### A task queue

Every **Add to queue** is a task that keeps the model, settings and save folder it was added with. Rename, reorder, change the folder or remove tasks; they run from the top down.

<img alt="Flow Music Automation: A task queue" src="docs/screenshots/en/queue.webp" width="760">

### Listen &amp; retry failures

Compact view for long lists, Detailed view with players right in the app. Filter Active / Done / Failed and search by prompt or title; failed songs say why and run again with one button.

<img alt="Flow Music Automation: Listen &amp; retry failures" src="docs/screenshots/en/results.webp" width="760">

### Stop without wasting credits

**Stop** puts songs in progress back in the queue; **Run now** picks each one up where it was instead of generating it again. Close the app and the queue is still there when you reopen it.

<img alt="Flow Music Automation: Stop without wasting credits" src="docs/screenshots/en/stop.webp" width="760">

### Import prompts from a file

Takes **TXT**, **CSV** (comma or semicolon detected, a "prompt" column is picked up, a cell with line breaks stays one prompt) and **Excel .xlsx**; you can also drag the file onto the box. Files saved in an old Windows code page still read correctly. Drafts save themselves, so closing the app loses nothing.

<img alt="Flow Music Automation: Import prompts from a file" src="docs/screenshots/en/import.webp" width="760">

### Many accounts, automatic failover

Credits and tier for every account in one list. When an account runs out of credits, is rate-limited or its session expires, the song moves to another account; expired accounts get a **Sign in again** button. Emails are partly hidden for screenshots.

<img alt="Flow Music Automation: Many accounts, automatic failover" src="docs/screenshots/en/accounts.webp" width="760">

### MP3, M4A or WAV

**M4A** is the small original (~3 MB per song), **MP3** 128-320 kbps is encoded on your computer from the original WAV, **WAV** is lossless (~30 MB per song). Files are numbered `1-1`, `1-2`… in prompt order, with cover art alongside.

<img alt="Flow Music Automation: MP3, M4A or WAV" src="docs/screenshots/en/settings.webp" width="760">

### 6 languages, light &amp; dark

English, Tiếng Việt, 简体中文, Español, Русский and العربية (right-to-left), in a light or dark theme. When the queue finishes, your computer shows a notification.

<img alt="Flow Music Automation: 6 languages, light &amp; dark" src="docs/screenshots/en/light.webp" width="760">

---

## Plans

One plan, time-based, no auto-renewal. The Flow Music Automation plan is its own plan, separate from G-Labs Studio Plus/Max. Prices are shown inside the app, and you pay there too.

| Plan | What you get |
|---|---|
| **Flow Music Automation plan** | Unlimited prompts and tasks · Parallel runs across many accounts · MP3, M4A, WAV with cover art · 1 computer at a time |

---

## Requirements and details

| | |
|---|---|
| **Operating system** | Windows 10 / 11 x64 · macOS Apple Silicon · macOS Intel |
| **Extra installs** | Google Chrome (to sign in to your Flow Music accounts) |
| **Account** | Your account (Google sign-in) with an active Flow Music Automation plan, plus one or more Google accounts that can use flowmusic.app |
| **Languages** | 6: English, Tiếng Việt, 简体中文, Español, Русский, العربية (right-to-left) |
| **Version** | [See the latest release on GitHub](https://github.com/duckmartians/Flow-Music-Automation/releases/latest) · the app updates itself |
| **Installing** | On Windows the installer is digitally signed by DUCKMARTIANS (if SmartScreen still appears for a new version, click *More info → Run anyway*); on macOS right-click → *Open* the first time. |

---

## Where your data lives

| What | Windows | macOS |
|---|---|---|
| Songs (change it in Settings or on the Create tab) | `%USERPROFILE%\Music\Flow Music Automation` | `~/Music/Flow Music Automation` |
| MCP & REST API results (change it on the MCP & REST API page) | `%USERPROFILE%\Music\Flow Music Automation\webhook\music` | `~/Music/Flow Music Automation/webhook/music` |
| Settings, Flow Music accounts, queue, history, webhook key | `%USERPROFILE%\.flowmusic-forge` | `~/.flowmusic-forge` |

Your Flow Music accounts and queue stay on your computer. The licence server is only used to check your plan; see the [Privacy Policy](https://duckspace.net/privacy.html).

---

## Troubleshooting

**A song says "Waiting for an account"**: no Flow Music account is enabled and usable. Turn one on in the Accounts tab, or sign in again to an account marked red.

**A song timed out**: Flow Music is slow right now. Raise **Timeout**, or lower threads per account. The app already tried other accounts before reporting the error.

**Signing in to an account doesn't open Chrome**: install [Google Chrome](https://www.google.com/chrome/) and try again.

**"Can't write to the save folder"**: the disk is full or the folder isn't writable. Choose another folder, then click Retry.

**The purchase screen opens when you press Run now**: your plan has expired, or the account was just signed in on another computer. Check the expiry date and renew.

**A webhook call returns `LICENSE_REQUIRED`**: open the app and sign in to an account with an active plan; `/api/health` still answers without one.

**Windows shows "Windows protected your PC"** - the installer is digitally signed by DUCKMARTIANS, but SmartScreen can still warn about a version that was just released. Check that the publisher is DUCKMARTIANS, then click **More info → Run anyway**.

**macOS says the app is damaged / won't open**: the app isn't signed with an Apple Developer ID. Right-click → **Open** the first time, or run `xattr -dr com.apple.quarantine "/Applications/Flow Music Automation.app"`.

**An update won't install**: download the latest version by hand from [Releases](https://github.com/duckmartians/Flow-Music-Automation/releases/latest).

Support: Telegram [@duckmartians](https://t.me/duckmartians) · [duckspace.net/support](https://duckspace.net/en/support/)

---

<sub>Flow Music Automation is an independent tool, not affiliated with or endorsed by Google. "Flow Music" and "Lyria" are trademarks of their owners. You are responsible for following Flow Music's terms and for your right to use the music you create.</sub>

---

## FAQ

**Where do the music credits come from?**<br>
From the Flow Music accounts you add to the app. The Flow Music Automation plan only unlocks the app; it doesn't include credits.

**How many songs does one prompt make?**<br>
One or two tracks, just like on flowmusic.app. Flow Music decides this for each prompt.

**Do I lose credits if I press Stop mid-run?**<br>
No extra credits: songs already sent are kept, and Run now resumes and downloads them instead of generating them again.

**Can I import prompts from Excel?**<br>
Yes: TXT, CSV (comma or semicolon, a "prompt" column is picked up) and Excel `.xlsx` (column A). You can also drag the file onto the box.

**Is there a free trial?**<br>
No - the app needs an active plan; without one it opens the purchase screen. You can buy the 1-month plan to try it.

**How many computers can I use?**<br>
One at a time - signing in on another computer signs the old one out.

**Where do my music and data go?**<br>
Music goes to `Music/Flow Music Automation` (changeable). Your Flow Music accounts, queue and settings stay on your computer. The license server is only used to check your plan - see the [Privacy Policy](https://duckspace.net/privacy.html#en).

**macOS says the app is damaged / won't open?**<br>
The app isn't signed with Apple. Right-click → *Open* the first time, or run `xattr -dr com.apple.quarantine "/Applications/Flow Music Automation.app"`.

**Where do I see prices and pay?**<br>
See prices and buy inside the app. The green badge in the title bar shows when your plan expires.

**Can I get a refund?**<br>
Yes, within the first 24 hours after payment. Details in the [Refund Policy](https://duckspace.net/refunds.html#en).

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip
- [MCP and REST API reference](WEBHOOK_INTEGRATION.en.md)

---

## More tools

- [Suno Downloader](https://duckspace.net/en/suno-downloader/)
- [G-Labs Music Forge](https://duckspace.net/en/music-forge/)
- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [G-Labs Voice Studio](https://duckspace.net/en/voice-studio/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Flow Music Automation is an independent tool, not affiliated with, sponsored or endorsed by Google. "Flow Music" and "Lyria" are trademarks of their owners. You are responsible for following Flow Music's terms and for your right to use the music you create.</sub>
