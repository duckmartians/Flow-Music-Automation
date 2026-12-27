# Flow Music Automation - Hướng dẫn MCP & REST API

> Dành cho lập trình viên, người tích hợp và trợ lý AI. Áp dụng từ phiên bản 1.0.7.

Trang **MCP & REST API** của ứng dụng chạy một máy chủ cục bộ, cho phép phần mềm khác tạo nhạc, làm tiếp bài hát và tạo video bằng chính tài khoản Flow Music của bạn. Có hai cách kết nối, chung một cổng và một khoá:

| Bạn dùng | Chọn | Mục |
|---|---|---|
| Claude Code, Codex, Cursor, Claude Desktop hoặc trợ lý AI khác | **MCP** | [3](#3-mcp-cho-trợ-lý-ai) |
| n8n, Make.com, Python, curl hoặc phần mềm của bạn | **REST API** | [4](#4-rest-api-gửi-hỏi-tải) |

---

## 1. Bật máy chủ

1. Mở ứng dụng, vào trang **MCP & REST API**.
2. Ở khối **Điều khiển Server**, bấm **Khởi động**. Khi máy chủ đang chạy, ô IP và cổng bị khoá. Bật **Tự động khởi động server khi mở ứng dụng** để lần nào mở cũng tự chạy.
3. Ở khối **Khóa API**, sao chép khoá. Nút **Tạo** đổi khoá mới, khoá cũ hết tác dụng ngay.

- **Địa chỉ:** mặc định `http://127.0.0.1:8799`. `127.0.0.1` chỉ nhận lệnh từ máy này. Nhập `0.0.0.0` hoặc IP LAN của máy để nhận lệnh từ mạng nội bộ, và mở cổng ở tường lửa. Muốn gọi qua Internet thì cần tunnel hoặc reverse proxy riêng.
- **Tài khoản và luồng:** dùng các tài khoản đang bật trong ứng dụng, cùng số luồng với trang Tạo nhạc.
- **Gói sử dụng:** tạo nhạc cần gói Flow Music Automation còn hạn. `GET /api/health` luôn trả lời.
- **Credit:** mỗi lượt tạo đều trừ credit của tài khoản Flow Music.
- **Lưu trữ kết quả:** tệp nằm ở `<thư mục lưu>/music`, mặc định `Music/Flow Music Automation/webhook/music`. Trang này hiện dung lượng, có thể tự xoá tệp cũ hơn N ngày và có nút **Dọn dẹp**. Link của tệp đã xoá trả `404`.
- **Tách riêng với bảng của bạn:** khoá chỉ thấy và dừng được các task tạo qua máy chủ này. Task vẫn chạy khi hàng chờ ở trang Tạo nhạc đang tạm dừng.
- **Khởi động lại:** task còn chờ lúc đóng ứng dụng sẽ bị huỷ (`status: "failed"`, `error: "CANCELED"`). Hãy gửi lại.

---

## 2. Xác thực

Gửi khoá bằng một trong hai header:

```
X-API-Key: <khoá-của-bạn>
```
```
Authorization: Bearer <khoá-của-bạn>
```

Thiếu hoặc sai khoá trả `401`. `GET /api/health` và `GET /api/files/{filename}` không cần khoá.

---

## 3. MCP cho trợ lý AI

### Kết nối

Ở trang **MCP & REST API**, chọn trợ lý bạn dùng, bấm **Sao chép**, rồi dán câu đó vào trợ lý. Trợ lý tự mở trang hướng dẫn trong ứng dụng và tự cài.

Muốn cài tay thì thêm một máy chủ **Streamable HTTP**:

- URL: `http://127.0.0.1:8799/mcp`
- Header: `Authorization: Bearer <khoá-của-bạn>`

Claude Code:

```
claude mcp add --transport http --scope user flowmusic http://127.0.0.1:8799/mcp --header "Authorization: Bearer KHOA_API_CUA_BAN"
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.flowmusic]
url = "http://127.0.0.1:8799/mcp"
http_headers = { "Authorization" = "Bearer KHOA_API_CUA_BAN" }
```

Cursor (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "flowmusic": { "url": "http://127.0.0.1:8799/mcp", "headers": { "Authorization": "Bearer KHOA_API_CUA_BAN" } } } }
```

Claude Desktop (`claude_desktop_config.json`, cần Node.js; cài xong thì thoát hẳn rồi mở lại Claude Desktop):

```json
{ "mcpServers": { "flowmusic": { "command": "npx", "args": ["-y", "mcp-remote", "http://127.0.0.1:8799/mcp", "--header", "X-API-Key:KHOA_API_CUA_BAN"] } } }
```

### Các công cụ

| Công cụ | Việc làm | Tham số chính |
|---|---|---|
| `list_models` | Mô hình, lựa chọn lời và sản xuất, giới hạn âm thanh tham chiếu | |
| `list_accounts` | Các tài khoản, credit và trạng thái bật / tắt | |
| `create_song` | Tạo một bài (1 hoặc 2 bản) | `prompt`\*, `title`, `lyrics`, `instrumental`, `length`, `bpm`, `seed`, `model`, `reference_audio`, `reference_image` |
| `edit_song` | Kéo dài, phối lại, làm lại một đoạn, cắt, tách lớp nhạc | `action`\*, `task_id` + `take` hoặc `source_file`, `prompt`, `seconds`, `start`, `end` |
| `create_video` | Video sóng nhạc, video AI ngắn, video nhạc trọn bài | `type`\*, `task_id` + `take` hoặc `source_file`, `style`, `seconds`, `start`, `aspect_ratio`, `resolution`, `subtitles`, `prompt`, `reference_image`, `approved_credits` |
| `get_task` | Trạng thái, rồi đường dẫn tệp, tên bài, thời lượng, lời | `task_id`\* |
| `list_tasks` | 50 task gần nhất | |
| `stop_task` | Dừng một task | `task_id`\* |

\* bắt buộc

- Các công cụ tạo và `get_task` nhận `wait_seconds` (0-50, mặc định 45). Chưa kịp xong thì gọi `get_task` với `task_id` vừa nhận.
- Tệp tham chiếu và tệp nguồn là **đường dẫn đầy đủ trên máy đang chạy ứng dụng**. Đường dẫn mạng bị từ chối.
- `create_video` với `type: "music_video"` tốn khoảng 12,5 credit mỗi giây. Lần gọi đầu chỉ trả về chi phí; trợ lý phải hỏi bạn rồi mới gọi lại kèm `approved_credits`.

---

## 4. REST API: gửi, hỏi, tải

| Method | Đường dẫn | Khoá | Mô tả |
|---|---|---|---|
| `GET` | `/api/health` | không | Trạng thái máy chủ và số task |
| `GET` | `/api/models` | có | Mô hình, lựa chọn, giới hạn âm thanh tham chiếu |
| `POST` | `/api/references?filename=ten.ext` | có | Tải lên âm thanh hoặc ảnh tham chiếu |
| `POST` | `/api/music/generate` | có | Tạo một bài |
| `POST` | `/api/music/edit` | có | Làm tiếp từ một bài, hoặc tạo video |
| `GET` | `/api/status/{task_id}` | có | Trạng thái, rồi kết quả hoặc lỗi |
| `GET` | `/api/result/{task_id}` | có | Chỉ kết quả, khi đã `completed` |
| `GET` | `/api/tasks` | có | 50 task gần nhất |
| `GET` | `/api/files/{filename}` | không | Tải tệp kết quả |
| `POST` | `/api/stop`, `/api/stop/{task_id}` | có | Dừng tất cả, hoặc một task (cũng nhận body `{"task_id":"..."}`) |

Dư dấu `/` ở cuối vẫn nhận. CORS mở, nên công cụ chạy trong trình duyệt gọi được.

### Bước 1: gửi

```
POST /api/music/generate
X-API-Key: <khoá>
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

Trả về HTTP `202`:

```json
{ "task_id": "g1760000000001", "status": "pending", "message": "Music task queued", "poll_url": "/api/status/g1760000000001" }
```

### Bước 2: hỏi trạng thái

Gọi `GET /api/status/{task_id}` vài giây một lần. Một bài thường mất một tới ba phút. `status` là `pending`, `running`, `completed`, `failed`, hoặc `expired` khi task không còn trong lịch sử.

Đang chạy:

```json
{ "task_id": "g176...", "type": "music", "status": "running", "prompt": "...", "created_at": 1760000000001, "progress": 58 }
```

Đã xong:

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

`type` là `video` với ba việc tạo video. `tracks` cùng thứ tự với `results`; mỗi mục có thể có `title`, `duration` (giây), `stem` và `lyrics`.

Bị lỗi:

```json
{ "task_id": "g176...", "type": "music", "status": "failed", "prompt": "...", "created_at": 1760000000001, "error": "lý do" }
```

### Bước 3: tải kết quả

Tải từng link trong `results`, không cần khoá. Một task tạo nhạc cho **1 hoặc 2 bản**, nên hãy duyệt hết danh sách. Nhạc theo định dạng chọn trong Cài đặt (M4A, MP3 hoặc WAV); video là MP4.

---

## 5. `POST /api/music/generate`

Chỉ `prompt` là bắt buộc.

| Trường | Kiểu | Ghi chú |
|---|---|---|
| `prompt` | string | Tối đa 5000 ký tự |
| `title` | string | Tối đa 100 ký tự |
| `lyrics` | string | Lời của bạn, tối đa 5000 ký tự. Dùng được `[Verse]`, `[Chorus]` |
| `instrumental` | boolean | `true` = không có giọng hát |
| `length` | number hoặc string | Số giây hoặc `"phút:giây"`, từ 5 giây tới 5 phút. Lyria 4 bám sát, Lyria 3.5 chỉ xem như gợi ý |
| `bpm` | number | 30-300, là gợi ý |
| `seed` | number | 0-2147483647 |
| `model` | string | Tên trong `GET /api/models`. Mặc định theo ứng dụng |
| `audio_reference` | string | `reference_id` của tệp âm thanh đã tải lên |
| `image_reference` | string | `reference_id` của ảnh đã tải lên |
| `ghostwriter` | string | Lời: `"standard"` hoặc `"pro"` |
| `producer` | string | Sản xuất: `"standard"` hoặc `"tiny"` (nhanh) |
| `timeoutSec` | number | Thời gian chờ tối đa mỗi bước, tính bằng giây |
| `task` | string | Nhãn hiện trong ứng dụng, tối đa 60 ký tự. Mặc định `"Webhook"` |

---

## 6. `POST /api/references`

Tải lên một tệp để làm tham chiếu hoặc làm bài nguồn. Thân request là chính tệp đó, không phải form.

```bash
curl -X POST "http://127.0.0.1:8799/api/references?filename=melody.mp3" \
  -H "X-API-Key: $KEY" --data-binary @melody.mp3
```
```json
{ "reference_id": "3f2a9c...", "kind": "audio", "name": "melody.mp3", "size": 1843200 }
```

- Âm thanh: mp3, wav, m4a, aac, ogg, flac, tối đa 60 MB. Mỗi mô hình còn có giới hạn riêng, xem ở `GET /api/models`.
- Ảnh: jpg, png, webp, tối đa 20 MB.
- Tệp không còn dùng tới sẽ bị xoá sau 30 ngày.

---

## 7. `POST /api/music/edit`

Làm tiếp từ một bài đã xong. Bài gốc được giữ nguyên, lệnh trả về một `task_id` mới.

**Bài nguồn**, chọn một:

- `task_id` của task đã xong, kèm `index` là số thứ tự bản nhạc (1 = bản đầu, mặc định 1).
- `source_reference`: `reference_id` của tệp âm thanh đã tải lên.

| `action` | Kết quả | Trường |
|---|---|---|
| `extend` | Viết thêm ở cuối bài | `seconds` (5-180, mặc định 30), `prompt` tuỳ chọn |
| `remix` | Bản mới dựa trên bài gốc | `prompt` (bắt buộc) |
| `replace` | Chỉ làm lại đoạn giữa hai mốc | `prompt` (bắt buộc), `start`, `end` |
| `trim` | Chỉ giữ đoạn giữa hai mốc | `start`, `end` |
| `stems` | 4 tệp: giọng hát, trống, bass, phần còn lại | |
| `video` | Ảnh bìa với sóng nhạc, trọn bài | `preset`: `modern`, `player` hoặc `simple` |
| `short_video` | Video AI ngắn | `seconds` (10-16, mặc định 15) |
| `music_video` | Video nhạc AI trọn bài | `seconds` (10-600, mặc định 30), `start`, `aspect_ratio` (`9:16` hoặc `16:9`), `resolution` (`720p` hoặc `1080p`), `subtitles`, `prompt`, `image_reference` |

`start` và `end` nhận số giây hoặc `"phút:giây"`, cách nhau ít nhất 1 giây.

> `music_video` tốn khoảng 12,5 credit mỗi giây và **chạy ngay** khi gọi qua REST. Hãy xác nhận chi phí trước khi gửi.

```json
{ "action": "extend", "task_id": "g1760000000001", "index": 1, "seconds": 30, "prompt": "add soft strings" }
```

---

## 8. Lỗi

| HTTP | Nghĩa |
|---|---|
| `400` | Thiếu hoặc sai trường, hoặc body không phải JSON |
| `400` | `NO_ACCOUNT`: không có tài khoản Flow Music nào đang bật |
| `400` | `REF_MISSING`: không thấy `reference_id`; `REF_TYPE`: loại tệp không hỗ trợ |
| `400` | `SOURCE_MISSING`: không có bài nguồn dùng được; `BAD_RANGE`: `start` và `end` quá sát |
| `400` | `LYRICS_TOO_LONG`: lời dài hơn 5000 ký tự |
| `401` | Thiếu hoặc sai khoá API |
| `403` | `LICENSE_REQUIRED`: đăng nhập hoặc gia hạn |
| `404` | Không thấy task hoặc tệp |
| `405` | Sai method, ví dụ `GET /mcp` |
| `413` | Body JSON quá 1 MB, hoặc `REF_TOO_BIG` khi tải tệp lên |

Task lỗi trong lúc chạy vẫn trả HTTP `200`, với `status: "failed"` và nội dung lỗi ở `error`.

---

## 9. Ví dụ

### bash

```bash
BASE=http://127.0.0.1:8799
KEY=KHOA_API_CUA_BAN

TID=$(curl -s -X POST $BASE/api/music/generate \
  -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  -d '{"prompt":"upbeat lofi hip hop, jazzy chords","length":60,"bpm":80}' | jq -r .task_id)

while :; do
  S=$(curl -s $BASE/api/status/$TID -H "X-API-Key: $KEY")
  echo "$S" | jq -r .status | grep -qE 'completed|failed|expired' && { echo "$S" | jq .; break; }
  sleep 5
done
```

### Python, có âm thanh tham chiếu

```python
import requests, time

BASE, KEY = "http://127.0.0.1:8799", {"X-API-Key": "KHOA_API_CUA_BAN"}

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
