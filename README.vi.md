<h1 align="center">Flow Music Automation: Tạo nhạc hàng loạt trên Google Flow Music</h1>

<p align="center"><b>Dán cả trăm prompt, ứng dụng tự tạo nhạc trên Google Flow Music bằng nhiều tài khoản cùng lúc và lưu gọn vào từng thư mục.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-setup.exe"><img alt="Flow Music Automation: Tải về Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-arm64.dmg"><img alt="Flow Music Automation: Tải về Mac Apple Silicon" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-intel.dmg"><img alt="Flow Music Automation: Tải về Mac Intel" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/flow-music-automation/"><img alt="Trang web" src="https://img.shields.io/badge/Trang%20web-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/flow-music-automation/"><img alt="Flow Music Automation - Tạo nhạc hàng loạt trên Google Flow Music" src="docs/screenshots/vi/cover.webp" width="860"></a></p>

Ứng dụng tạo nhạc hàng loạt trên Google Flow Music (Lyria): dán danh sách prompt, xếp task vào hàng chờ, chạy song song trên nhiều tài khoản và tự lưu MP3, M4A, WAV về máy.

**Hướng dẫn đầy đủ, ảnh và video: [duckspace.net/flow-music-automation](https://duckspace.net/flow-music-automation/)**

---

## Bắt đầu

### Tải về

Mở bản phát hành mới nhất ở **[Releases](https://github.com/duckmartians/Flow-Music-Automation/releases/latest)** rồi tải tệp đúng với máy:

| Máy của bạn | Tải tệp | Ghi chú |
|---|---|---|
| 🪟 **Windows 10 / 11 (64-bit)** | [`Flow-Music-Automation-setup.exe`](https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-setup.exe) | Bộ cài |
| 🍎 **Mac chip Apple (M1/M2/M3/M4)** | [`Flow-Music-Automation-mac-arm64.dmg`](https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-arm64.dmg) | Mac từ khoảng cuối 2020 về sau |
| 🍎 **Mac chip Intel** | [`Flow-Music-Automation-mac-intel.dmg`](https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-intel.dmg) | Mac đời cũ (trước 2020) |

**Không chắc Mac của bạn chip gì?** Bấm biểu tượng  ở góc trên bên trái → **About This Mac**:
- Có dòng **Chip** ghi "Apple M1 / M2 / M3…" → tải bản **arm64**.
- Có dòng **Processor** ghi "Intel…" → tải bản **intel**.

> Tải nhầm bản **Intel** cho máy Apple thì vẫn chạy được nhưng chậm hơn; còn tải nhầm bản **arm64** cho máy Intel sẽ **không mở được**. Nên chọn đúng.

Ngoài ứng dụng, bạn cần:

| Cần có | Ghi chú |
|---|---|
| **Google Chrome** | Ứng dụng mở Chrome để bạn đăng nhập tài khoản Flow Music |
| **Tài khoản Flow Music** | Một hoặc nhiều tài khoản Google đã dùng được [flowmusic.app](https://www.flowmusic.app); nhạc tạo ra trừ credit của các tài khoản này |

### Cài đặt

<details open>
<summary><b>🪟 Trên Windows</b></summary>

1. Mở tệp **`Flow-Music-Automation-setup.exe`** vừa tải.
2. Bộ cài đã ký số, nhà phát hành **DUCKMARTIANS**. Nếu bản mới vẫn hiện bảng **"Windows protected your PC"** (SmartScreen), kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info** → **Run anyway**.
3. Bộ cài tự chạy (không cần quyền admin, không phải chọn thư mục) và tự mở ứng dụng khi cài xong. Lần sau mở **Flow Music Automation** từ **Start Menu** hoặc lối tắt ngoài màn hình.

</details>

<details open>
<summary><b>🍎 Trên macOS</b></summary>

1. Mở tệp **`.dmg`** vừa tải, rồi **kéo Flow Music Automation vào thư mục Applications**.
2. Vào **Applications**, **chuột phải** (hoặc Control-click) vào **Flow Music Automation** → **Open** → bấm **Open** lần nữa trong hộp thoại. *(Ứng dụng chỉ ký ad-hoc, không có Apple Developer ID, nên **lần đầu** phải mở theo cách này; từ lần sau mở bình thường.)*
3. Nếu macOS báo ứng dụng **"bị hỏng / không mở được"**, hoặc không có nút Open, mở **Terminal** và dán:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Flow Music Automation.app"
   ```
   Rồi mở lại ứng dụng.

</details>

### Các bước đầu tiên

1. **Thêm tài khoản Flow Music** - Bấm Đăng nhập bằng trình duyệt rồi đăng nhập Google trong cửa sổ Chrome vừa mở; ứng dụng tự lấy phiên, bạn không phải dán gì. Thêm bao nhiêu tài khoản cũng được.
2. **Dán prompt, chia task** - Mỗi dòng một prompt hoặc nhập tệp TXT / CSV / Excel. Chọn model, số luồng, chế độ lưu rồi Thêm vào hàng chờ; xếp bao nhiêu task cũng được.
3. **Bấm Chạy ngay** - Các task chạy lần lượt, mỗi prompt ra 1-2 bản nhạc, được lưu vào thư mục riêng của task và đánh số theo thứ tự prompt.

[Xem video hướng dẫn](https://www.youtube.com/watch?v=nittyboAXuk)

---

## Tính năng

Dữ liệu trong ảnh là dữ liệu mẫu.

### Prompt hàng loạt, chạy song song

Mỗi dòng một prompt, hoặc tách bằng dòng trống để một prompt viết được nhiều dòng (JSON). Đặt **tổng luồng** (1-20) và **luồng mỗi tài khoản** (1-12); thanh trên cùng báo đã xong bao nhiêu và còn bao lâu.

<img alt="Flow Music Automation: Prompt hàng loạt, chạy song song" src="docs/screenshots/vi/create.webp" width="760">

### Hàng chờ theo task

Mỗi lần **Thêm vào hàng chờ** là một task giữ nguyên model, cài đặt và nơi lưu lúc thêm. Đổi tên, đổi thứ tự, đổi thư mục, xoá task; các task chạy lần lượt từ trên xuống.

<img alt="Flow Music Automation: Hàng chờ theo task" src="docs/screenshots/vi/queue.webp" width="760">

### Nghe thử &amp; thử lại bài lỗi

Kiểu Gọn cho danh sách dài, kiểu Chi tiết có thanh nghe ngay trong ứng dụng. Lọc Đang chạy / Xong / Lỗi, tìm theo prompt hay tên bài; bài lỗi ghi rõ lý do và chạy lại bằng một nút.

<img alt="Flow Music Automation: Nghe thử &amp; thử lại bài lỗi" src="docs/screenshots/vi/results.webp" width="760">

### Dừng mà không tốn thêm credit

**Dừng** đưa bài đang tạo về hàng chờ; bấm **Chạy ngay** lại thì ứng dụng nối tiếp đúng bài đã gửi, không tạo lại từ đầu. Đóng ứng dụng rồi mở lại, hàng chờ vẫn còn nguyên.

<img alt="Flow Music Automation: Dừng mà không tốn thêm credit" src="docs/screenshots/vi/stop.webp" width="760">

### Nhập prompt từ tệp

Nhận **TXT**, **CSV** (tự nhận dấu phẩy / chấm phẩy và cột "prompt", ô có xuống dòng vẫn là một prompt) và **Excel .xlsx**; kéo thả tệp vào ô cũng được. Tệp lưu bằng bảng mã Windows cũ vẫn đọc đúng chữ có dấu. Bản nháp được tự lưu, đóng ứng dụng cũng không mất.

<img alt="Flow Music Automation: Nhập prompt từ tệp" src="docs/screenshots/vi/import.webp" width="760">

### Nhiều tài khoản, tự đổi khi lỗi

Credit và gói từng tài khoản trong một bảng. Tài khoản nào hết credit, bị giới hạn hay hết phiên thì bài tự chuyển sang tài khoản khác; tài khoản hết phiên có nút **Đăng nhập lại**. Email được che một phần khi chụp màn hình.

<img alt="Flow Music Automation: Nhiều tài khoản, tự đổi khi lỗi" src="docs/screenshots/vi/accounts.webp" width="760">

### MP3, M4A hay WAV

**M4A** là bản gốc nhẹ (~3 MB/bài), **MP3** 128-320 kbps mã hoá ngay trên máy từ bản WAV gốc, **WAV** không nén (~30 MB/bài). Tệp đánh số `1-1`, `1-2`… theo thứ tự prompt, ảnh bìa lưu kèm.

<img alt="Flow Music Automation: MP3, M4A hay WAV" src="docs/screenshots/vi/settings.webp" width="760">

### 6 ngôn ngữ, sáng &amp; tối

English, Tiếng Việt, 简体中文, Español, Русский và العربية (viết phải→trái), giao diện sáng hoặc tối. Hàng chờ chạy xong thì máy hiện thông báo.

<img alt="Flow Music Automation: 6 ngôn ngữ, sáng &amp; tối" src="docs/screenshots/vi/light.webp" width="760">

---

## Các gói

Một gói duy nhất, theo thời hạn, không tự gia hạn. Gói Flow Music Automation là gói riêng, tách khỏi Plus/Max của G-Labs Studio. Xem giá và thanh toán ngay trong ứng dụng.

| Gói | Bao gồm |
|---|---|
| **Gói Flow Music Automation** | Prompt và task không giới hạn · Chạy song song trên nhiều tài khoản · MP3, M4A, WAV kèm ảnh bìa · 1 máy tại một thời điểm |

---

## Yêu cầu và thông tin

| | |
|---|---|
| **Hệ điều hành** | Windows 10 / 11 x64 · macOS Apple Silicon · macOS Intel |
| **Cần cài thêm** | Google Chrome (để đăng nhập tài khoản Flow Music) |
| **Tài khoản** | Tài khoản của bạn (đăng nhập Google) có gói Flow Music Automation còn hạn, cùng một hoặc nhiều tài khoản Google dùng được flowmusic.app |
| **Ngôn ngữ** | 6 ngôn ngữ: English, Tiếng Việt, 简体中文, Español, Русский, العربية (viết phải→trái) |
| **Phiên bản** | [Xem bản mới nhất trên GitHub](https://github.com/duckmartians/Flow-Music-Automation/releases/latest) · ứng dụng tự cập nhật |
| **Lưu ý khi cài** | Windows: bộ cài đã ký số, nhà phát hành DUCKMARTIANS (nếu SmartScreen vẫn hiện với bản mới, bấm *More info → Run anyway*); macOS chuột phải → *Open* lần đầu. |

---

## Nơi lưu dữ liệu

| Thứ gì | Windows | macOS |
|---|---|---|
| Nhạc tạo ra (đổi được trong Cài đặt / trang Tạo nhạc) | `%USERPROFILE%\Music\Flow Music Automation` | `~/Music/Flow Music Automation` |
| Kết quả MCP & REST API (đổi được ở trang MCP & REST API) | `%USERPROFILE%\Music\Flow Music Automation\webhook\music` | `~/Music/Flow Music Automation/webhook/music` |
| Cài đặt, tài khoản Flow Music, hàng chờ, lịch sử, khoá webhook | `%USERPROFILE%\.flowmusic-forge` | `~/.flowmusic-forge` |

Tài khoản Flow Music và hàng chờ chỉ nằm trên máy bạn. Máy chủ bản quyền chỉ dùng để kiểm tra gói, xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html).

---

## Khắc phục sự cố

**Bài báo "Chờ tài khoản"**: không còn tài khoản Flow Music nào đang bật và dùng được. Bật tài khoản ở thẻ Tài khoản, hoặc đăng nhập lại tài khoản bị đánh dấu đỏ.

**Bài báo quá thời gian**: Flow Music đang chậm. Tăng **Chờ tối đa**, hoặc giảm số luồng mỗi tài khoản. Ứng dụng đã tự thử tài khoản khác trước khi báo lỗi.

**Đăng nhập tài khoản không mở được Chrome**: cài [Google Chrome](https://www.google.com/chrome/) rồi thử lại.

**"Không ghi được vào thư mục lưu"**: ổ đĩa đầy hoặc thư mục không có quyền ghi. Chọn thư mục khác rồi bấm Thử lại.

**Bấm Chạy ngay thì hiện màn mua gói**: gói hết hạn, hoặc tài khoản vừa đăng nhập ở máy khác. Xem ngày hết hạn và gia hạn.

**Gọi webhook bị trả `LICENSE_REQUIRED`**: mở ứng dụng và đăng nhập tài khoản có gói còn hạn; `/api/health` vẫn trả lời khi chưa có gói.

**Windows hiện bảng "Windows protected your PC"** - bộ cài đã ký số DUCKMARTIANS, nhưng SmartScreen vẫn có thể cảnh báo với bản vừa phát hành. Kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info → Run anyway**.

**macOS báo app bị hỏng / không mở được**: ứng dụng không ký bằng Apple Developer ID. Lần đầu hãy chuột phải → **Open**, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/Flow Music Automation.app"`.

**Cập nhật không cài được**: tải bản mới nhất thủ công ở [Releases](https://github.com/duckmartians/Flow-Music-Automation/releases/latest).

Hỗ trợ: Telegram [@duckmartians](https://t.me/duckmartians) · [duckspace.net/support](https://duckspace.net/support/)

---

<sub>Flow Music Automation là công cụ độc lập, không liên kết hay được Google bảo trợ. "Flow Music" và "Lyria" là thương hiệu của chủ sở hữu. Bạn chịu trách nhiệm tuân thủ điều khoản của Flow Music và quyền sử dụng nhạc tạo ra.</sub>

---

## Câu hỏi thường gặp

**Credit tạo nhạc lấy từ đâu?**<br>
Từ chính các tài khoản Flow Music bạn thêm vào ứng dụng. Gói Flow Music Automation chỉ mở khoá ứng dụng, không kèm credit.

**Mỗi prompt ra mấy bài?**<br>
Một hoặc hai bản nhạc, như khi tạo trên flowmusic.app. Flow Music tự quyết theo từng prompt.

**Đang chạy mà bấm Dừng có mất credit không?**<br>
Không tốn thêm: bài đã gửi được giữ lại, bấm Chạy ngay thì ứng dụng nối tiếp và tải bài về, không tạo lại từ đầu.

**Nhập prompt từ Excel được không?**<br>
Được: TXT, CSV (dấu phẩy hoặc chấm phẩy, tự nhận cột "prompt") và Excel `.xlsx` (cột A). Kéo thả tệp vào ô cũng được.

**Có bản dùng thử miễn phí không?**<br>
Không - ứng dụng cần gói còn hạn; chưa có gói thì ứng dụng mở màn mua. Bạn có thể mua gói 1 tháng để dùng thử.

**Dùng được mấy máy?**<br>
Một máy tại một thời điểm - đăng nhập trên máy khác thì máy cũ tự đăng xuất.

**Nhạc và dữ liệu nằm ở đâu?**<br>
Nhạc ở `Music/Flow Music Automation` (đổi được). Tài khoản Flow Music, hàng chờ và cài đặt nằm trên máy bạn. Máy chủ bản quyền chỉ dùng để kiểm tra gói - xem [Chính sách quyền riêng tư](https://duckspace.net/privacy.html#vi).

**macOS báo ứng dụng hỏng / không mở được?**<br>
Ứng dụng chưa ký với Apple. Lần đầu chuột phải → *Open*, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/Flow Music Automation.app"`.

**Xem giá và thanh toán ở đâu?**<br>
Xem giá và mua ngay trong ứng dụng. Ô xanh trên thanh tiêu đề hiện ngày hết hạn gói.

**Có hoàn tiền không?**<br>
Có, trong 24 giờ đầu tiên sau khi thanh toán. Chi tiết ở [Chính sách hoàn tiền](https://duckspace.net/refunds.html#vi).

---

## Tài liệu

- [Hướng dẫn chi tiết](docs/GUIDE.vi.md): từng trang, từng tuỳ chọn và mẹo dùng
- [Tài liệu MCP và REST API](WEBHOOK_INTEGRATION.vi.md)

---

## Công cụ khác

- [Suno Downloader](https://duckspace.net/suno-downloader/)
- [G-Labs Music Forge](https://duckspace.net/music-forge/)
- [G-Labs Studio](https://duckspace.net/g-labs-studio/)
- [G-Labs Voice Studio](https://duckspace.net/voice-studio/)
- [Xem mọi ứng dụng](https://duckspace.net/apps/)

---

<p align="center"><a href="https://duckspace.net/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Flow Music Automation là công cụ độc lập, không liên kết và không được Google tài trợ hoặc xác nhận. "Flow Music" và "Lyria" là thương hiệu của chủ sở hữu. Bạn chịu trách nhiệm tuân thủ điều khoản của Flow Music và quyền sử dụng nhạc tạo ra.</sub>
