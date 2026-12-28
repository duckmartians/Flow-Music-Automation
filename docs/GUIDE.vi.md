# Flow Music Automation: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/flow-music-automation](https://duckspace.net/flow-music-automation/)

---

## Đăng nhập &amp; mua gói

**Tạo nhạc cần gói Flow Music Automation còn hạn, không có bản miễn phí.** Mở ứng dụng, đăng nhập bằng Google. Chưa có gói vẫn xem và thiết lập được mọi thứ (tài khoản, prompt, cài đặt, MCP & REST API); màn mua gói mở ra khi bấm **Chạy ngay** / **Thêm vào hàng chờ**, hoặc từ nút **Mua gói** trên thanh tiêu đề. Gói là gói riêng, tách khỏi các gói của G-Labs Studio, tính theo thời hạn và không tự gia hạn.

Gói nào cũng mở toàn bộ tính năng. Xem giá và thanh toán ngay trong ứng dụng. Một tài khoản dùng **một máy tại một thời điểm**: đăng nhập máy khác thì máy cũ bị đẩy ra. Ô xanh trên thanh tiêu đề hiện ngày hết hạn gói.

Ứng dụng **tự cập nhật**: viên phiên bản trên thanh tiêu đề kiểm tra GitHub Releases, tải bộ cài mới và **kiểm mã băm SHA-256** với mã GitHub công bố trước khi dùng; tệp tải về bị hỏng hoặc bị sửa sẽ không bao giờ được cài. Trên Windows ứng dụng chạy bộ cài mới luôn; trên macOS ứng dụng mở tệp `.dmg` mới để bạn kéo ứng dụng vào Applications lần nữa.

---

## Lần chạy đầu tiên

1. **Thêm tài khoản Flow Music** ở thẻ **Tài khoản**: bấm **Đăng nhập bằng trình duyệt**, đăng nhập Google trong cửa sổ Chrome vừa mở, ứng dụng tự lấy phiên (không phải dán gì). Lặp lại cho mỗi tài khoản. Có proxy thì dán vào ô bên cạnh trước khi bấm.
2. **Nhập prompt** ở thẻ **Tạo nhạc**: mỗi dòng một prompt, hoặc **Nhập tệp** TXT / CSV / Excel. Mỗi prompt ra **1-2 bản nhạc**.
3. **Chọn model và cách lưu**: model, viết lời, sản xuất, số luồng, chế độ lưu, tên task, thư mục lưu.
4. Bấm **Chạy ngay**. Muốn xếp nhiều đợt thì bấm **Thêm vào hàng chờ** cho từng đợt rồi mới **Chạy ngay**: các task chạy lần lượt.
5. Bài xong hiện ngay trong danh sách: bấm ▶ để nghe thử, biểu tượng thư mục để mở tệp trong Explorer / Finder.

---

## Tính năng

- **Prompt hàng loạt**: mỗi dòng một prompt, hoặc tách bằng dòng trống để một prompt viết được nhiều dòng (ví dụ JSON). Nhập tệp TXT, CSV (tự nhận dấu `,` / `;`, cột "prompt"), Excel `.xlsx`, hoặc kéo thả tệp vào ô. Bản nháp tự lưu.
- **Hàng chờ theo task** (như G-Labs Studio): mỗi lần thêm là một task, giữ nguyên model, cài đặt và nơi lưu lúc thêm. Đổi tên, đổi thứ tự, đổi thư mục lưu, xoá task trong **Quản lý hàng chờ**.
- **Chạy song song trên nhiều tài khoản**: đặt tổng số luồng (1-20) và số luồng mỗi tài khoản (1-12). Tài khoản hết credit, bị giới hạn hay hết phiên thì ứng dụng tự chuyển sang tài khoản khác.
- **Dừng không mất credit**: **Dừng** đưa bài đang tạo về hàng chờ; bấm **Chạy ngay** lại thì ứng dụng nối tiếp đúng bài đã gửi, không tạo lại từ đầu. Đóng ứng dụng, mở lại hàng chờ vẫn còn.
- **Model Lyria**: Lyria 4 / Lyria 3.5, viết lời Chuẩn / Pro, sản xuất Chuẩn / Nhanh.
- **Định dạng**: **M4A** (bản gốc, nhẹ), **MP3** 128-320 kbps (mã hoá ngay trên máy từ bản WAV gốc), **WAV** (không nén). Ảnh bìa lưu kèm.
- **File dễ tìm**: thư mục riêng cho mỗi task (đặt theo ngày giờ + tên task) hoặc lưu chung một thư mục; tệp đánh số `1-1`, `1-2`, `2-1`… theo thứ tự prompt.
- **Theo dõi kết quả**: kiểu Gọn / Chi tiết, lọc Đang chạy / Xong / Lỗi, tìm theo prompt hay tên bài, nghe thử ngay trong ứng dụng, thử lại bài lỗi bằng một nút. Danh sách hàng nghìn bài vẫn mượt.
- **Báo khi xong**: thông báo hệ thống (kèm nháy taskbar trên Windows) khi cả hàng chờ chạy xong.
- **Quản lý tài khoản**: credit từng tài khoản, gói, proxy riêng, bật / tắt, đăng nhập lại tài khoản hết phiên, mở hồ sơ Chrome của tài khoản. Email được che một phần (bấm con mắt để xem).
- **MCP & REST API**: máy chủ cục bộ có cổng và khoá riêng. Trợ lý AI như Claude Code, Codex, Cursor tạo nhạc qua MCP; n8n, Make.com và đoạn mã của bạn dùng REST API. Tài liệu đầy đủ: [`WEBHOOK_INTEGRATION.vi.md`](../WEBHOOK_INTEGRATION.vi.md).
- **6 ngôn ngữ**: English · Tiếng Việt · 简体中文 · Español · Русский · العربية (viết phải→trái); giao diện sáng / tối.

---

## Các trang

### 🎵 Tạo nhạc

![Tạo nhạc](screenshots/vi/create.webp)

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

![Hàng chờ](screenshots/vi/queue.webp)

Mỗi dòng là một task với số prompt, cài đặt, trạng thái, tiến độ và thư mục lưu. Task chạy lần lượt từ trên xuống: dùng mũi tên để đổi thứ tự, bút chì để đổi tên, bấm vào chế độ lưu hay thư mục để đổi nơi lưu (chỉ đổi được khi task chưa bắt đầu).

### 🎧 Kết quả

![Kết quả chi tiết](screenshots/vi/results.webp)

Kiểu **Gọn** cho danh sách dài, kiểu **Chi tiết** có thanh nghe đầy đủ và tài khoản đã tạo bài. Bài lỗi ghi rõ lý do (quá thời gian, hết credit, mạng…); **Thử lại N bài lỗi** chạy lại cả loạt. **Dọn** chỉ xoá khỏi danh sách, tệp nhạc trên đĩa vẫn giữ.

### 👤 Tài khoản

![Tài khoản](screenshots/vi/accounts.webp)

Danh sách tài khoản Flow Music với credit, gói, proxy và lần làm mới gần nhất. Mở thẻ là ứng dụng tự làm mới tài khoản đã lâu chưa kiểm. Tài khoản hết phiên được đánh dấu đỏ, có nút **Đăng nhập lại** (giữ nguyên proxy). Tài khoản vừa bị Flow Music giới hạn sẽ "nghỉ" vài giây rồi tự dùng lại.

Proxy nhận dạng `host:port`, `user:pass@host:port`, `host:port:user:pass` hoặc `http://` / `socks5://…`.

### 🌐 MCP & REST API

Cho trợ lý AI và phần mềm khác tạo nhạc bằng ứng dụng. Hai cách kết nối dùng chung cổng và khoá:

- **Điều khiển Server**: IP (`127.0.0.1` = chỉ máy này, `0.0.0.0` hoặc IP LAN = máy khác trong mạng gọi được), cổng (mặc định `8799`), URL kèm nút sao chép, **Khởi động** / **Dừng Server**, và **Tự động khởi động server khi mở ứng dụng**.
- **Khóa API**: **Tạo** đổi khoá mới (khoá cũ hết tác dụng ngay), **Sao chép** để chép khoá.
- **MCP**: chọn Claude Code, Codex, Cursor, Claude Desktop hoặc trợ lý khác, sao chép câu có sẵn rồi dán vào trợ lý. Trợ lý tự cài, sau đó bạn chỉ cần tả bài hát mình muốn.
- **REST API**: có sẵn ví dụ cho trợ lý AI, cURL, Python và n8n / Make. Ngoài tạo bài mới còn tải lên được âm thanh hoặc ảnh tham chiếu, kéo dài, phối lại, làm lại một đoạn, cắt, tách lớp nhạc và tạo video.
- **Lưu trữ kết quả**: nhạc lưu ở thư mục riêng (`<thư mục lưu>/music`), có dung lượng đang dùng, tự xoá tệp cũ hơn 1 / 3 / 7 / 14 / 30 ngày và nút **Dọn dẹp** chỉ đụng tới thư mục con đó.
- **Nhật ký request**: mọi lượt gọi kèm kết quả.

Tài liệu đầy đủ: [`WEBHOOK_INTEGRATION.vi.md`](../WEBHOOK_INTEGRATION.vi.md) ([English](../WEBHOOK_INTEGRATION.en.md)).

### ⚙️ Cài đặt

![Cài đặt](screenshots/vi/settings.webp)

Ngôn ngữ, giao diện sáng / tối, thư mục lưu mặc định và định dạng tải:

| Chọn | Tệp | Ghi chú |
|---|---|---|
| **M4A** | `.m4a` | Bản AAC gốc Flow Music trả về, nhẹ (~3 MB/bài) |
| **MP3** | `.mp3` | Mã hoá trên máy từ bản WAV gốc, 128 / 192 / 256 / 320 kbps; mở được ở mọi phần mềm |
| **WAV** | `.wav` | Bản không nén gốc, chất lượng cao nhất (~30 MB/bài) |

**Lưu trữ kết quả** cho biết nhạc đang chiếm bao nhiêu dung lượng, có thể tự xoá bài cũ hơn N ngày, nút **Dọn dẹp** (chỉ xoá tệp ứng dụng đã tạo: thư mục task đặt tên theo ngày giờ và các bài trong lịch sử) và **Xoá cache profile** cho các profile Chrome của tài khoản (không mất đăng nhập).

Bên dưới là thông tin bản quyền: tài khoản, mã khách hàng, ngày hết hạn.

### 🌗 Giao diện sáng &amp; 🌍 ngôn ngữ

![Giao diện sáng](screenshots/vi/light.webp)

![Giao diện phải→trái (العربية)](screenshots/08-rtl-arabic.png)
