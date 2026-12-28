# Flow Music Automation: detailed guide

[Back to the README](../README.md) · [duckspace.net/en/flow-music-automation](https://duckspace.net/en/flow-music-automation/)

---

## Sign in &amp; get a plan

**Creating music needs an active Flow Music Automation plan. There is no free tier.** Open the app and sign in with Google. Without a plan you can still look around and set everything up (accounts, prompts, settings, MCP & REST API); the purchase screen opens when you press **Run now** / **Add to queue**, or from the **Get a plan** button in the title bar. The plan is separate from the G-Labs Studio plans, is time-based and never auto-renews.

Every plan unlocks every feature. Prices are shown inside the app, and you pay there too. One account runs on **one computer at a time**: signing in on another computer signs the old one out. The green badge in the title bar shows when your plan expires.

The app **updates itself**: the version badge in the title bar checks GitHub Releases, downloads the new installer and **checks its SHA-256 checksum** against the one GitHub publishes before using it; a corrupted or altered download is never installed. On Windows the app runs the new installer right away; on macOS it opens the new `.dmg` so you can drag the app into Applications again.

---

## First run

1. **Add your Flow Music accounts** on the **Accounts** tab: click **Sign in with browser**, sign in to Google in the Chrome window that opens, and the app captures the session itself (nothing to paste). Repeat for each account. If you use proxies, paste one in the box next to the button first.
2. **Enter prompts** on the **Create** tab: one prompt per line, or **Import file** from TXT / CSV / Excel. Each prompt makes **1-2 tracks**.
3. **Choose the model and how to save**: model, lyrics, production, threads, save mode, task name, save folder.
4. Click **Run now**. To line up several batches, click **Add to queue** for each one and then **Run now**: the tasks run one after another.
5. Finished songs appear in the list right away: click ▶ to listen, or the folder icon to show the file in Explorer / Finder.

---

## Features

- **Batch prompts**: one prompt per line, or split by blank lines so one prompt can span several lines (JSON, for example). Import TXT, CSV (`,` or `;` detected, a "prompt" column is picked up), Excel `.xlsx`, or drag a file onto the box. Drafts are saved automatically.
- **Task queue** (like G-Labs Studio): every batch you add is a task that keeps the model, settings and save folder it was added with. Rename, reorder, change the folder or remove tasks in the **Queue** window.
- **Parallel across accounts**: set total threads (1-20) and threads per account (1-12). When an account runs out of credits, is rate-limited or its session expires, the app moves the song to another account.
- **Stop without losing credits**: **Stop** puts songs in progress back in the queue; **Run now** picks each one up where it was instead of generating it again. Close the app and the queue is still there when you reopen it.
- **Lyria models**: Lyria 4 / Lyria 3.5, Standard / Pro lyrics, Standard / Fast production.
- **Formats**: **M4A** (the original, small), **MP3** 128-320 kbps (encoded on your computer from the original WAV), **WAV** (lossless). Cover art is saved alongside.
- **Easy-to-find files**: one folder per task (named by date, time and task name) or everything in one folder; files are numbered `1-1`, `1-2`, `2-1`… in prompt order.
- **Follow the results**: Compact / Detailed views, Active / Done / Failed filters, search by prompt or title, listen inside the app, retry every failed song with one button. Lists of thousands of songs stay smooth.
- **Know when it's done**: a system notification (plus a flashing taskbar button on Windows) when the whole queue finishes.
- **Account manager**: credits, tier, per-account proxy, on/off switch, sign in again when a session expires, open the account's Chrome profile. Emails are partly hidden (click the eye to show them).
- **MCP & REST API**: a local server with its own port and key. AI agents such as Claude Code, Codex and Cursor create music through MCP; n8n, Make.com and your own scripts use the REST API. Full reference: [`WEBHOOK_INTEGRATION.en.md`](../WEBHOOK_INTEGRATION.en.md).
- **6 languages**: English · Tiếng Việt · 简体中文 · Español · Русский · العربية (right-to-left); light and dark themes.

---

## Screens

### 🎵 Create

![Create](screenshots/en/create.webp)

Prompts and settings on the left, results grouped by task on the right. The bar at the top shows how many prompts are done, how many are running and how long is left.

| Field | Meaning |
|---|---|
| **Model** | Lyria 4 or Lyria 3.5 |
| **Lyrics** | Standard, or Pro (better lyrics, slower) |
| **Production** | Standard, or Fast (finishes sooner) |
| **Total threads** | Songs created at the same time across all accounts (1-20) |
| **Per account** | Songs at the same time on one account (1-12) |
| **Timeout** | Minutes to wait per song; after that it tries another account (1-30) |
| **Save mode** | Folder per task, or all in one folder |
| **Task name** | Leave empty to name it by date and time |

**Run now**: with prompts typed, they become a new task and run; with none, the queue continues. **Pause**: running songs finish, waiting ones stay queued. **Stop**: interrupts running songs too and puts them back in the queue.

### 📋 Queue

![Queue](screenshots/en/queue.webp)

Each row is a task with its prompt count, settings, status, progress and save folder. Tasks run from the top down: use the arrows to reorder, the pencil to rename, and click the save mode or folder to change where it saves (only before the task has started).

### 🎧 Results

![Detailed results](screenshots/en/results.webp)

**Compact** suits long lists; **Detailed** adds full players and the account that made each song. Failed songs say why (timeout, out of credits, network…); **Retry N failed** runs them all again. **Clean up** only removes songs from the list; the files stay on disk.

### 👤 Accounts

![Accounts](screenshots/en/accounts.webp)

Your Flow Music accounts with credits, tier, proxy and last refresh. Opening the tab refreshes accounts that haven't been checked for a while. An expired session is marked red with a **Sign in again** button (the proxy is kept). An account Flow Music just rate-limited rests for a few seconds and comes back on its own.

Proxies can be `host:port`, `user:pass@host:port`, `host:port:user:pass` or `http://` / `socks5://…`.

### 🌐 MCP & REST API

Let AI agents and other programs create music with the app. Both ways in use the same port and key:

- **Server Control**: IP (`127.0.0.1` = this computer only, `0.0.0.0` or a LAN IP = other machines on your network), port (default `8799`), URL with a copy button, **Start Server** / **Stop Server**, and **Auto-start server when app launches**.
- **API Key**: **Generate** makes a new key (the old one stops working at once), **Copy** copies it.
- **MCP**: choose Claude Code, Codex, Cursor, Claude Desktop or another agent, copy the sentence and paste it into the agent. It sets itself up, then you just describe the song you want.
- **REST API**: ready-made examples for an AI agent, cURL, Python and n8n / Make. Besides creating songs, it can upload audio or image references, extend, remix, redo a part, trim, split into stems and make videos.
- **Result storage**: these songs are saved in their own folder (`<save folder>/music`), with disk usage, auto-delete for files older than 1 / 3 / 7 / 14 / 30 days and a **Clean up** button that only touches that subfolder.
- **Request log**: every call with its result.

Full reference: [`WEBHOOK_INTEGRATION.en.md`](../WEBHOOK_INTEGRATION.en.md) ([Tiếng Việt](../WEBHOOK_INTEGRATION.vi.md)).

### ⚙️ Settings

![Settings](screenshots/en/settings.webp)

Language, light / dark theme, default save folder and download format:

| Choice | File | Notes |
|---|---|---|
| **M4A** | `.m4a` | The original AAC file from Flow Music, small (~3 MB per song) |
| **MP3** | `.mp3` | Encoded on your computer from the original WAV, 128 / 192 / 256 / 320 kbps; plays everywhere |
| **WAV** | `.wav` | The original lossless file, best quality (~30 MB per song) |

**Result storage** shows how much space the songs take, can auto-delete songs older than N days, has a **Clean up** button (only files the app created: date-named task folders and songs in the history) and **Clear profile cache** for the Chrome profiles of your accounts (you stay signed in).

Below that is your licence: account, customer ID and expiry date.

### 🌗 Light theme &amp; 🌍 languages

![Light theme](screenshots/en/light.webp)

![Right-to-left layout (العربية)](screenshots/08-rtl-arabic.png)
