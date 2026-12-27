<h1 align="center">Flow Music Automation</h1>

<p align="center"><b>App desktop (Windows &amp; macOS) tạo nhạc hàng loạt trên Google Flow Music (Lyria): dán cả danh sách prompt, chia task vào hàng chờ, chạy song song trên nhiều tài khoản và tự lưu MP3 / M4A / WAV về máy.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-setup.exe"><img alt="Tải về cho Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>&nbsp;
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-arm64.dmg"><img alt="Tải về cho macOS (Apple Silicon)" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-macOS%20Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white"></a>&nbsp;
  <a href="https://github.com/duckmartians/Flow-Music-Automation/releases/latest/download/Flow-Music-Automation-mac-intel.dmg"><img alt="Tải về cho macOS (Intel)" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-macOS%20Intel-555555?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

![Flow Music Automation](docs/screenshots/vi/cover.webp)

---

## Cài đặt

### Bước 1 - Chọn đúng bản cho máy của bạn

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

Ngoài app, bạn cần:

| Cần có | Ghi chú |
|---|---|
| **Google Chrome** | App mở Chrome để bạn đăng nhập tài khoản Flow Music |
| **Tài khoản Flow Music** | Một hoặc nhiều tài khoản Google đã dùng được [flowmusic.app](https://www.flowmusic.app); nhạc tạo ra trừ credit của các tài khoản này |

### Bước 2 - Cài đặt

<details open>
<summary><b>🪟 Trên Windows</b></summary>

1. Mở tệp **`Flow-Music-Automation-setup.exe`** vừa tải.
2. Bộ cài đã ký số, nhà phát hành **DUCKMARTIANS**. Nếu bản mới vẫn hiện bảng **"Windows protected your PC"** (SmartScreen), kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info** → **Run anyway**.
3. Bộ cài tự chạy (không cần quyền admin, không phải chọn thư mục) và tự mở app khi cài xong. Lần sau mở **Flow Music Automation** từ **Start Menu** hoặc lối tắt ngoài màn hình.

</details>

<details open>
<summary><b>🍎 Trên macOS</b></summary>

1. Mở tệp **`.dmg`** vừa tải, rồi **kéo Flow Music Automation vào thư mục Applications**.
2. Vào **Applications**, **chuột phải** (hoặc Control-click) vào **Flow Music Automation** → **Open** → bấm **Open** lần nữa trong hộp thoại. *(App chỉ ký ad-hoc, không có Apple Developer ID, nên **lần đầu** phải mở theo cách này; từ lần sau mở bình thường.)*
3. Nếu macOS báo app **"bị hỏng / không mở được"**, hoặc không có nút Open, mở **Terminal** và dán:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Flow Music Automation.app"
   ```
   Rồi mở lại app.

</details>

### Bước 3 - Đăng nhập &amp; mua gói

**Tạo nhạc cần gói Flow Music Automation còn hạn, không có bản miễn phí.** Mở app, đăng nhập bằng Google. Chưa có gói vẫn xem và thiết lập được mọi thứ (tài khoản, prompt, cài đặt, MCP & REST API); màn mua gói mở ra khi bấm **Chạy ngay** / **Thêm vào hàng chờ**, hoặc từ nút **Mua gói** trên thanh tiêu đề. Gói là gói riêng, tách khỏi các gói của G-Labs Studio, tính theo thời hạn và không tự gia hạn:

| Thời hạn | Chuyển khoản QR (VietQR) | PayPal / USDT |
|---|---|---|
| 1 tháng | 70.000₫ | $4 |
| 6 tháng | 350.000₫ | $20 |
| 1 năm | 700.000₫ | $40 |

![Mua gói](docs/screenshots/06-buy.png)

Gói nào cũng mở toàn bộ tính năng. Thanh toán ngay trong app bằng **QR ngân hàng (VietQR)**, **PayPal** hoặc **USDT** (USDT kích hoạt thủ công: trả xong nhắn Telegram [@duckmartians](https://t.me/duckmartians) như màn mua gói hướng dẫn). Một tài khoản dùng **một máy tại một thời điểm**: đăng nhập máy khác thì máy cũ bị đẩy ra. Ô xanh trên thanh tiêu đề hiện ngày hết hạn gói.

App **tự cập nhật**: viên phiên bản trên thanh tiêu đề kiểm tra GitHub Releases, tải bộ cài mới và **kiểm mã băm SHA-256** với mã GitHub công bố trước khi dùng; tệp tải về bị hỏng hoặc bị sửa sẽ không bao giờ được cài. Trên Windows app chạy bộ cài mới luôn; trên macOS app mở tệp `.dmg` mới để bạn kéo app vào Applications lần nữa.

---

## Lần chạy đầu tiên

1. **Thêm tài khoản Flow Music** ở thẻ **Tài khoản**: bấm **Đăng nhập bằng trình duyệt**, đăng nhập Google trong cửa sổ Chrome vừa mở, app tự lấy phiên (không phải dán gì). Lặp lại cho mỗi tài khoản. Có proxy thì dán vào ô bên cạnh trước khi bấm.
2. **Nhập prompt** ở thẻ **Tạo nhạc**: mỗi dòng một prompt, hoặc **Nhập tệp** TXT / CSV / Excel. Mỗi prompt ra **1-2 bản nhạc**.
3. **Chọn model và cách lưu**: model, viết lời, sản xuất, số luồng, chế độ lưu, tên task, thư mục lưu.
4. Bấm **Chạy ngay**. Muốn xếp nhiều đợt thì bấm **Thêm vào hàng chờ** cho từng đợt rồi mới **Chạy ngay**: các task chạy lần lượt.
5. Bài xong hiện ngay trong danh sách: bấm ▶ để nghe thử, biểu tượng thư mục để mở file trong Explorer / Finder.

---

## Tính năng

- **Prompt hàng loạt**: mỗi dòng một prompt, hoặc tách bằng dòng trống để một prompt viết được nhiều dòng (ví dụ JSON). Nhập tệp TXT, CSV (tự nhận dấu `,` / `;`, cột "prompt"), Excel `.xlsx`, hoặc kéo thả tệp vào ô. Bản nháp tự lưu.
- **Hàng chờ theo task** (như G-Labs Studio): mỗi lần thêm là một task, giữ nguyên model, cài đặt và nơi lưu lúc thêm. Đổi tên, đổi thứ tự, đổi thư mục lưu, xoá task trong **Quản lý hàng chờ**.
- **Chạy song song trên nhiều tài khoản**: đặt tổng số luồng (1-20) và số luồng mỗi tài khoản (1-12). Tài khoản hết credit, bị giới hạn hay hết phiên thì app tự chuyển sang tài khoản khác.
- **Dừng không mất credit**: **Dừng** đưa bài đang tạo về hàng chờ; bấm **Chạy ngay** lại thì app nối tiếp đúng bài đã gửi, không tạo lại từ đầu. Đóng app, mở lại hàng chờ vẫn còn.
- **Model Lyria**: Lyria 4 / Lyria 3.5, viết lời Chuẩn / Pro, sản xuất Chuẩn / Nhanh.
- **Định dạng**: **M4A** (bản gốc, nhẹ), **MP3** 128-320 kbps (mã hoá ngay trên máy từ bản WAV gốc), **WAV** (không nén). Ảnh bìa lưu kèm.
- **File dễ tìm**: thư mục riêng cho mỗi task (đặt theo ngày giờ + tên task) hoặc lưu chung một thư mục; file đánh số `1-1`, `1-2`, `2-1`… theo thứ tự prompt.
- **Theo dõi kết quả**: kiểu Gọn / Chi tiết, lọc Đang chạy / Xong / Lỗi, tìm theo prompt hay tên bài, nghe thử ngay trong app, thử lại bài lỗi bằng một nút. Danh sách hàng nghìn bài vẫn mượt.
- **Báo khi xong**: thông báo hệ thống (kèm nháy taskbar trên Windows) khi cả hàng chờ chạy xong.
- **Quản lý tài khoản**: credit từng tài khoản, gói, proxy riêng, bật / tắt, đăng nhập lại tài khoản hết phiên, mở hồ sơ Chrome của tài khoản. Email được che một phần (bấm con mắt để xem).
- **MCP & REST API**: máy chủ cục bộ có cổng và khoá riêng. Trợ lý AI như Claude Code, Codex, Cursor tạo nhạc qua MCP; n8n, Make.com và đoạn mã của bạn dùng REST API. Tài liệu đầy đủ: [`WEBHOOK_INTEGRATION.vi.md`](WEBHOOK_INTEGRATION.vi.md).
- **6 ngôn ngữ**: English · Tiếng Việt · 简体中文 · Español · Русский · العربية (viết phải→trái); giao diện sáng / tối.

---

## Các trang

### 🎵 Tạo nhạc

![Tạo nhạc](docs/screenshots/vi/create.webp)

Cột trái là prompt và cài đặt, cột phải là kết quả chia theo task. Thanh trên cùng cho biết đã xong bao nhiêu prompt, bao nhiêu đang chạy, còn bao lâu.

| Ô | Ý nghĩa |
|---|---|
| **Model** | Lyria 4 hoặc Lyria 3.5 |
| **Viết lời** | Chuẩn, hoặc Pro (viết kỹ hơn nhưng chậm hơn) |
| **Sản xuất** | Chuẩn, hoặc Nhanh (ra bài sớm hơn) |
| **Tổng luồng** | Số bài chạy cùng lúc trên toàn bộ tài khoản (1-20) |
| **Mỗi tài khoản** | Số bài chạy cùng lúc trên một tài khoản (1-12) |
| **Chờ tối đa** | Số phút chờ mỗi bài; quá hạn thì tự thử tài khoản khác (1-30) |
| **Chế độ lưu** | Thư mục theo task, hoặc lưu chung một thư mục |
| **Tên task** | Để trống thì đặt theo ngày giờ |

Nút **Chạy ngay**: có prompt đang nhập thì thành task mới rồi chạy; không có thì chạy tiếp hàng chờ. **Tạm dừng**: bài đang chạy chạy nốt, bài chờ giữ nguyên. **Dừng**: ngắt cả bài đang chạy và đưa về hàng chờ.

### 📋 Hàng chờ

![Hàng chờ](docs/screenshots/vi/queue.webp)

Mỗi dòng là một task với số prompt, cài đặt, trạng thái, tiến độ và thư mục lưu. Task chạy lần lượt từ trên xuống: dùng mũi tên để đổi thứ tự, bút chì để đổi tên, bấm vào chế độ lưu hay thư mục để đổi nơi lưu (chỉ đổi được khi task chưa bắt đầu).

### 🎧 Kết quả

![Kết quả chi tiết](docs/screenshots/vi/results.webp)

Kiểu **Gọn** cho danh sách dài, kiểu **Chi tiết** có thanh nghe đầy đủ và tài khoản đã tạo bài. Bài lỗi ghi rõ lý do (quá thời gian, hết credit, mạng…); **Thử lại N bài lỗi** chạy lại cả loạt. **Dọn** chỉ xoá khỏi danh sách, file nhạc trên đĩa vẫn giữ.

### 👤 Tài khoản

![Tài khoản](docs/screenshots/vi/accounts.webp)

Danh sách tài khoản Flow Music với credit, gói, proxy và lần làm mới gần nhất. Mở thẻ là app tự làm mới tài khoản đã lâu chưa kiểm. Tài khoản hết phiên được đánh dấu đỏ, có nút **Đăng nhập lại** (giữ nguyên proxy). Tài khoản vừa bị Flow Music giới hạn sẽ "nghỉ" vài giây rồi tự dùng lại.

Proxy nhận dạng `host:port`, `user:pass@host:port`, `host:port:user:pass` hoặc `http://` / `socks5://…`.

### 🌐 MCP & REST API

Cho trợ lý AI và phần mềm khác tạo nhạc bằng ứng dụng. Hai cách kết nối dùng chung cổng và khoá:

- **Điều khiển Server**: IP (`127.0.0.1` = chỉ máy này, `0.0.0.0` hoặc IP LAN = máy khác trong mạng gọi được), cổng (mặc định `8799`), URL kèm nút sao chép, **Khởi động** / **Dừng Server**, và **Tự động khởi động server khi mở ứng dụng**.
- **Khóa API**: **Tạo** đổi khoá mới (khoá cũ hết tác dụng ngay), **Sao chép** để chép khoá.
- **MCP**: chọn Claude Code, Codex, Cursor, Claude Desktop hoặc trợ lý khác, sao chép câu có sẵn rồi dán vào trợ lý. Trợ lý tự cài, sau đó bạn chỉ cần tả bài hát mình muốn.
- **REST API**: có sẵn ví dụ cho trợ lý AI, cURL, Python và n8n / Make. Ngoài tạo bài mới còn tải lên được âm thanh hoặc ảnh tham chiếu, kéo dài, phối lại, làm lại một đoạn, cắt, tách lớp nhạc và tạo video.
- **Lưu trữ kết quả**: nhạc lưu ở thư mục riêng (`<thư mục lưu>/music`), có dung lượng đang dùng, tự xoá tệp cũ hơn 1 / 3 / 7 / 14 / 30 ngày và nút **Dọn dẹp** chỉ đụng tới thư mục con đó.
- **Nhật ký request**: mọi lượt gọi kèm kết quả.

Tài liệu đầy đủ: [`WEBHOOK_INTEGRATION.vi.md`](WEBHOOK_INTEGRATION.vi.md) ([English](WEBHOOK_INTEGRATION.en.md)).

### ⚙️ Cài đặt

![Cài đặt](docs/screenshots/vi/settings.webp)

Ngôn ngữ, giao diện sáng / tối, thư mục lưu mặc định và định dạng tải:

| Chọn | File | Ghi chú |
|---|---|---|
| **M4A** | `.m4a` | Bản AAC gốc Flow Music trả về, nhẹ (~3 MB/bài) |
| **MP3** | `.mp3` | Mã hoá trên máy từ bản WAV gốc, 128 / 192 / 256 / 320 kbps; mở được ở mọi phần mềm |
| **WAV** | `.wav` | Bản không nén gốc, chất lượng cao nhất (~30 MB/bài) |

**Lưu trữ kết quả** cho biết nhạc đang chiếm bao nhiêu dung lượng, có thể tự xoá bài cũ hơn N ngày, nút **Dọn dẹp** (chỉ xoá file app đã tạo: thư mục task đặt tên theo ngày giờ và các bài trong lịch sử) và **Xoá cache profile** cho các profile Chrome của tài khoản (không mất đăng nhập).

Bên dưới là thông tin bản quyền: tài khoản, mã khách hàng, ngày hết hạn.

### 🌗 Giao diện sáng &amp; 🌍 ngôn ngữ

![Giao diện sáng](docs/screenshots/vi/light.webp)

![Giao diện phải→trái (العربية)](docs/screenshots/08-rtl-arabic.png)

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

**Bài báo quá thời gian**: Flow Music đang chậm. Tăng **Chờ tối đa**, hoặc giảm số luồng mỗi tài khoản. App đã tự thử tài khoản khác trước khi báo lỗi.

**Đăng nhập tài khoản không mở được Chrome**: cài [Google Chrome](https://www.google.com/chrome/) rồi thử lại.

**"Không ghi được vào thư mục lưu"**: ổ đĩa đầy hoặc thư mục không có quyền ghi. Chọn thư mục khác rồi bấm Thử lại.

**Bấm Chạy ngay thì hiện màn mua gói**: gói hết hạn, hoặc tài khoản vừa đăng nhập ở máy khác. Xem ngày hết hạn và gia hạn.

**Gọi webhook bị trả `LICENSE_REQUIRED`**: mở app và đăng nhập tài khoản có gói còn hạn; `/api/health` vẫn trả lời khi chưa có gói.

**Windows hiện bảng "Windows protected your PC"** - bộ cài đã ký số DUCKMARTIANS, nhưng SmartScreen vẫn có thể cảnh báo với bản vừa phát hành. Kiểm tra nhà phát hành là DUCKMARTIANS rồi bấm **More info → Run anyway**.

**macOS báo app bị hỏng / không mở được**: app không ký bằng Apple Developer ID. Lần đầu hãy chuột phải → **Open**, hoặc chạy `xattr -dr com.apple.quarantine "/Applications/Flow Music Automation.app"`.

**Cập nhật không cài được**: tải bản mới nhất thủ công ở [Releases](https://github.com/duckmartians/Flow-Music-Automation/releases/latest).

Hỗ trợ: Telegram [@duckmartians](https://t.me/duckmartians) · [duckspace.net/support](https://duckspace.net/support/)

---

<sub>Flow Music Automation là công cụ độc lập, không liên kết hay được Google bảo trợ. "Flow Music" và "Lyria" là thương hiệu của chủ sở hữu. Bạn chịu trách nhiệm tuân thủ điều khoản của Flow Music và quyền sử dụng nhạc tạo ra.</sub>
