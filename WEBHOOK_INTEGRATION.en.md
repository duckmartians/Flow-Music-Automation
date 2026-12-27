# Flow Music Automation - MCP & REST API Guide

> For developers, integrators and AI agents. Applies to version 1.0.7 and newer.

The **MCP & REST API** page of the app runs a local server that lets other programs create music, follow-up versions and videos with your own Flow Music accounts. There are two ways in, on the same port and with the same key:

| You use | Choose | Section |
|---|---|---|
| Claude Code, Codex, Cursor, Claude Desktop or another AI agent | **MCP** | [3](#3-mcp-for-ai-agents) |
| n8n, Make.com, Python, curl or your own program | **REST API** | [4](#4-rest-api-submit-poll-download) |

---

## 1. Start the server

1. Open the app and go to **MCP & REST API**.
2. In **Server Control**, click **Start Server**. IP and port are locked while it runs. Turn on **Auto-start server when app launches** to have it ready every time.
3. In **API Key**, copy the key. **Generate** makes a new one, and the old key stops working at once.

- **Address:** `http://127.0.0.1:8799` by default. `127.0.0.1` accepts calls from this computer only. Enter `0.0.0.0` or the computer's LAN IP to accept calls from your network, and allow the port in the firewall. Internet access needs your own tunnel or reverse proxy.
- **Accounts and threads:** calls use the accounts enabled in the app, with the same Total threads and Per account settings as the Create page.
- **Plan:** creating needs an active Flow Music Automation plan. `GET /api/health` always answers.
- **Credits:** every generation spends the credits of your Flow Music accounts.
- **Result storage:** files are saved in `<save folder>/music`, by default `Music/Flow Music Automation/webhook/music`. The page shows the space in use, can delete files older than N days, and has a **Clean up** button. The link of a deleted file returns `404`.
- **Separate from your own list:** the key only sees and stops tasks created through this server. These tasks run even when the queue on the Create page is paused.
- **Restarts:** a task still waiting when the app closes is canceled (`status: "failed"`, `error: "CANCELED"`). Send it again.

---

## 2. Authentication

Send the key in either header:

```
X-API-Key: <your-api-key>
```
```
Authorization: Bearer <your-api-key>
```

A missing or wrong key returns `401`. `GET /api/health` and `GET /api/files/{filename}` need no key.

---

## 3. MCP for AI agents

### Connect

On the **MCP & REST API** page, choose your agent, click **Copy**, and paste the sentence into it. The agent opens the setup page of your app and configures itself.

To configure it by hand, add a **Streamable HTTP** server:

- URL: `http://127.0.0.1:8799/mcp`
- Header: `Authorization: Bearer <your-api-key>`

Claude Code:

```
claude mcp add --transport http --scope user flowmusic http://127.0.0.1:8799/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.flowmusic]
url = "http://127.0.0.1:8799/mcp"
http_headers = { "Authorization" = "Bearer YOUR_API_KEY" }
```

Cursor (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "flowmusic": { "url": "http://127.0.0.1:8799/mcp", "headers": { "Authorization": "Bearer YOUR_API_KEY" } } } }
```

Claude Desktop (`claude_desktop_config.json`, needs Node.js; quit and reopen Claude Desktop afterwards):

```json
{ "mcpServers": { "flowmusic": { "command": "npx", "args": ["-y", "mcp-remote", "http://127.0.0.1:8799/mcp", "--header", "X-API-Key:YOUR_API_KEY"] } } }
```

### Tools

| Tool | What it does | Main parameters |
|---|---|---|
| `list_models` | Models, lyric and production options, reference audio limits | |
| `list_accounts` | Accounts with credits and on/off state | |
| `create_song` | Create one song (1 or 2 takes) | `prompt`\*, `title`, `lyrics`, `instrumental`, `length`, `bpm`, `seed`, `model`, `reference_audio`, `reference_image` |
| `edit_song` | Extend, remix, redo a part, trim, split into stems | `action`\*, `task_id` + `take` or `source_file`, `prompt`, `seconds`, `start`, `end` |
| `create_video` | Waveform video, short AI video, full music video | `type`\*, `task_id` + `take` or `source_file`, `style`, `seconds`, `start`, `aspect_ratio`, `resolution`, `subtitles`, `prompt`, `reference_image`, `approved_credits` |
| `get_task` | Status, then file paths, titles, durations and lyrics | `task_id`\* |
| `list_tasks` | The 50 most recent tasks | |
| `stop_task` | Stop one task | `task_id`\* |

\* required

- Creating tools and `get_task` accept `wait_seconds` (0-50, default 45). When the result is not ready in time, call `get_task` with the returned `task_id`.
- References and source files are **absolute paths on the computer that runs the app**. Network paths are refused.
- `create_video` with `type: "music_video"` costs about 12.5 credits per second. The first call only returns the cost; the agent has to ask you, then call again with `approved_credits`.

---

## 4. REST API: submit, poll, download

| Method | Path | Key | Description |
|---|---|---|---|
| `GET` | `/api/health` | no | Server state and task counts |
| `GET` | `/api/models` | yes | Models, options and reference audio limits |
| `POST` | `/api/references?filename=name.ext` | yes | Upload an audio or image reference |
| `POST` | `/api/music/generate` | yes | Create a song |
| `POST` | `/api/music/edit` | yes | Follow-up work on a song, or a video |
| `GET` | `/api/status/{task_id}` | yes | Task status, then the result or error |
| `GET` | `/api/result/{task_id}` | yes | Result only, once `completed` |
| `GET` | `/api/tasks` | yes | The 50 most recent tasks |
| `GET` | `/api/files/{filename}` | no | Download a result file |
| `POST` | `/api/stop`, `/api/stop/{task_id}` | yes | Stop all tasks, or one (also as body `{"task_id":"..."}`) |

A trailing slash is accepted. CORS is open, so tools running in a browser can call the API.

### Step 1: submit

```
POST /api/music/generate
X-API-Key: <key>
Content-Type: application/json
```
```json
{
  "prompt": "calm lofi hip hop, jazzy chords",
  "model": "Lyria 4",
  "length": 60,
  "instrumental": true
}
```

Answer, HTTP `202`:

```json
{ "task_id": "g1760000000001", "status": "pending", "message": "Music task queued", "poll_url": "/api/status/g1760000000001" }
```

### Step 2: poll

Call `GET /api/status/{task_id}` every few seconds. A song usually takes one to three minutes. `status` is `pending`, `running`, `completed`, `failed`, or `expired` when the task is no longer in the history.

Running:

```json
{ "task_id": "g176...", "type": "music", "status": "running", "prompt": "...", "created_at": 1760000000001, "progress": 58 }
```

Completed:

```json
{
  "task_id": "g176...",
  "type": "music",
  "status": "completed",
  "prompt": "...",
  "created_at": 1760000000001,
  "results": ["http://127.0.0.1:8799/api/files/Calm%20Piano.m4a"],
  "titles": ["Calm Piano"],
  "tracks": [{ "title": "Calm Piano", "duration": 60.1 }],
  "completed_at": 1760000060123
}
```

`type` is `video` for the three video actions. `tracks` follows the order of `results`; each item can have `title`, `duration` (seconds), `stem` and `lyrics`.

Failed:

```json
{ "task_id": "g176...", "type": "music", "status": "failed", "prompt": "...", "created_at": 1760000000001, "error": "reason" }
```

### Step 3: download

Download each link in `results`; no key is needed. A song task gives **1 or 2 takes**, so loop over the list. Songs use the format chosen in Settings (M4A, MP3 or WAV); videos are MP4.

---

## 5. `POST /api/music/generate`

Only `prompt` is required.

| Field | Type | Notes |
|---|---|---|
| `prompt` | string | Up to 5000 characters |
| `title` | string | Up to 100 characters |
| `lyrics` | string | Your own lyrics, up to 5000 characters. `[Verse]` and `[Chorus]` tags work |
| `instrumental` | boolean | `true` = no vocals |
| `length` | number or string | Seconds or `"m:ss"`, 5 seconds to 5 minutes. Lyria 4 follows it closely, Lyria 3.5 takes it as a hint |
| `bpm` | number | 30-300, a hint |
| `seed` | number | 0-2147483647 |
| `model` | string | A name from `GET /api/models`. Default: the app's |
| `audio_reference` | string | `reference_id` of an uploaded audio file |
| `image_reference` | string | `reference_id` of an uploaded image |
| `ghostwriter` | string | Lyrics: `"standard"` or `"pro"` |
| `producer` | string | Production: `"standard"` or `"tiny"` (fast) |
| `timeoutSec` | number | Maximum wait per step, in seconds |
| `task` | string | Label shown in the app, up to 60 characters. Default `"Webhook"` |

---

## 6. `POST /api/references`

Upload a file to use as a reference or as the source of an edit. The request body is the raw file, not a form.

```bash
curl -X POST "http://127.0.0.1:8799/api/references?filename=melody.mp3" \
  -H "X-API-Key: $KEY" --data-binary @melody.mp3
```
```json
{ "reference_id": "3f2a9c...", "kind": "audio", "name": "melody.mp3", "size": 1843200 }
```

- Audio: mp3, wav, m4a, aac, ogg, flac, up to 60 MB. Each model also has its own limit, listed by `GET /api/models`.
- Image: jpg, png, webp, up to 20 MB.
- An unused file is deleted after 30 days.

---

## 7. `POST /api/music/edit`

Work on a finished song. The original is kept, and the call returns a new `task_id`.

**Source**, one of:

- `task_id` of a completed task, plus `index` for the take (1 = first, default 1).
- `source_reference`: the `reference_id` of an uploaded audio file.

| `action` | Result | Fields |
|---|---|---|
| `extend` | Adds time at the end | `seconds` (5-180, default 30), optional `prompt` |
| `remix` | New version based on the song | `prompt` (required) |
| `replace` | Redoes only the part between two times | `prompt` (required), `start`, `end` |
| `trim` | Keeps only the part between two times | `start`, `end` |
| `stems` | 4 files: vocals, drums, bass, other | |
| `video` | Cover art with a sound wave, the whole song | `preset`: `modern`, `player` or `simple` |
| `short_video` | Short AI video | `seconds` (10-16, default 15) |
| `music_video` | Full AI music video | `seconds` (10-600, default 30), `start`, `aspect_ratio` (`9:16` or `16:9`), `resolution` (`720p` or `1080p`), `subtitles`, `prompt`, `image_reference` |

`start` and `end` take seconds or `"m:ss"` and must be at least 1 second apart.

> `music_video` costs about 12.5 credits per second and **starts at once** over REST. Confirm the cost before you send it.

```json
{ "action": "extend", "task_id": "g1760000000001", "index": 1, "seconds": 30, "prompt": "add soft strings" }
```

---

## 8. Errors

| HTTP | Meaning |
|---|---|
| `400` | Missing or invalid field, or the body is not JSON |
| `400` | `NO_ACCOUNT`: no enabled Flow Music account |
| `400` | `REF_MISSING`: unknown `reference_id`; `REF_TYPE`: unsupported file |
| `400` | `SOURCE_MISSING`: no usable source song; `BAD_RANGE`: `start` and `end` too close |
| `400` | `LYRICS_TOO_LONG`: more than 5000 characters |
| `401` | Missing or wrong API key |
| `403` | `LICENSE_REQUIRED`: sign in or renew |
| `404` | Task or file not found |
| `405` | Wrong method, for example `GET /mcp` |
| `413` | JSON body over 1 MB, or `REF_TOO_BIG` for an upload |

A task that fails while running returns HTTP `200` with `status: "failed"` and an `error` text.

---

## 9. Examples

### bash

```bash
BASE=http://127.0.0.1:8799
KEY=YOUR_API_KEY

TID=$(curl -s -X POST $BASE/api/music/generate \
  -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  -d '{"prompt":"upbeat lofi hip hop, jazzy chords","length":60,"bpm":80}' | jq -r .task_id)

while :; do
  S=$(curl -s $BASE/api/status/$TID -H "X-API-Key: $KEY")
  echo "$S" | jq -r .status | grep -qE 'completed|failed|expired' && { echo "$S" | jq .; break; }
  sleep 5
done
```

### Python, with an audio reference

```python
import requests, time

BASE, KEY = "http://127.0.0.1:8799", {"X-API-Key": "YOUR_API_KEY"}

with open("melody.mp3", "rb") as f:
    ref = requests.post(BASE + "/api/references", params={"filename": "melody.mp3"}, headers=KEY, data=f).json()

task = requests.post(BASE + "/api/music/generate", headers=KEY, json={
    "prompt": "acoustic folk, warm female voice",
    "audio_reference": ref["reference_id"],
    "length": "1:30",
}).json()

while True:
    st = requests.get(BASE + "/api/status/" + task["task_id"], headers=KEY).json()
    if st["status"] not in ("pending", "running"):
        break
    time.sleep(5)

for i, url in enumerate(st.get("results", []), 1):
    open(f"song_{i}" + url[url.rfind("."):], "wb").write(requests.get(url).content)
print(st.get("titles") or st.get("error"))
```
