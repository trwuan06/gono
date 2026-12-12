<div align="center">

# GọnỔ

**Phần mềm giải phóng dung lượng ổ cứng nhẹ, nhanh và an toàn cho Windows.**

[![Phiên bản mới nhất](https://img.shields.io/github/v/release/trwuan06/gono?label=Phi%C3%AAn%20b%E1%BA%A3n&color=7c6dff&style=for-the-badge)](https://github.com/trwuan06/gono/releases/latest)
[![Lượt tải](https://img.shields.io/github/downloads/trwuan06/gono/total?label=L%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=22c55e&style=for-the-badge)](https://github.com/trwuan06/gono/releases)
[![Nền tảng](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows)](https://github.com/trwuan06/gono/releases/latest)
[![Công nghệ](https://img.shields.io/badge/Rust%20%2B%20Slint-Native-f97316?style=for-the-badge&logo=rust)](https://github.com/trwuan06/gono)

[Tải xuống bản mới nhất](https://github.com/trwuan06/gono/releases/latest) · [Báo lỗi / Góp ý](https://github.com/trwuan06/gono/issues)

</div>

---

## Tại sao nên dùng GọnỔ?

- **Siêu nhẹ & nhanh**: Viết hoàn toàn bằng **Rust + Slint** (ứng dụng native, không dùng Electron/WebView), khởi động tức thì và quét ổ cứng tốc độ cao.
- **Hiểu đúng rác thực tế tại Việt Nam**: Nhận diện cache/bộ cài cũ của **Zalo, CapCut, Adobe (Premiere, After Effects, Photoshop), Figma, Chrome, Discord**, file tải trùng trong `Downloads` / `Desktop`, cũng như bộ đệm lập trình & AI (`node_modules`, `npm`, `pip`, `NuGet`, `Docker`, `HuggingFace`).
- **An toàn trước tiên**: Bạn luôn xem trước và chủ động chọn mục cần xoá. Mặc định chuyển vào **Thùng rác** để có thể khôi phục; không đụng vào tệp hệ thống hay dữ liệu đám mây.
- **Riêng tư tuyệt đối**: Miễn phí, không quảng cáo, không cần tài khoản, không thu thập hay gửi dữ liệu người dùng ra ngoài.

---

## Tính năng chính

| Chức năng | Mô tả |
| :--- | :--- |
| **Dọn nhanh** | Quét và dọn tệp tạm Windows, Crash Dumps, gói cập nhật cũ, bộ cài bỏ quên, cache trình duyệt theo từng hồ sơ *(giữ nguyên lịch sử, cookie & đăng nhập)*, cache Media (CapCut, Adobe/Photoshop, Figma), cache Zalo, file tải trùng, Docker/NPM/PIP/HuggingFace; hỗ trợ tìm kiếm & loại trừ tệp không muốn dọn. |
| **Dọn sâu** | Quét toàn ổ để phát hiện các thư mục rác, dự án cũ ít dùng (`node_modules`, `target`, build cache...) chiếm nhiều dung lượng. |
| **Cây thư mục** | Trực quan hoá dung lượng từng thư mục từ lớn đến nhỏ, biết ngay thứ gì đang "ngốn" ổ cứng. |
| **Tệp lớn** | Liệt kê các tệp cá nhân từ 100 MB trở lên (lớn nhất xếp trên, tự bỏ qua tệp hệ thống, ứng dụng và game) để tự chọn dọn nhanh. |
| **Ứng dụng** | Liệt kê ứng dụng đã cài, phát hiện phần mềm lâu không mở để gỡ gọn gàng. |
| **Tình trạng ổ cứng** | Theo dõi nhanh dung lượng trống và tình trạng sức khoẻ ổ đĩa, hỗ trợ **Bỏ qua / Báo lại** cảnh báo theo từng ổ. |
| **Tuỳ biến & Cập nhật** | Giao diện Sáng / Tối / Tự động theo máy, tuỳ chỉnh cỡ chữ (80% – 110%), hỗ trợ 6 ngôn ngữ (Tiếng Việt, English, Deutsch, Français, Español, Português) và tự động báo khi có bản mới. |

---

## Tải xuống & Cài đặt

Tải trực tiếp tại trang **[Releases](https://github.com/trwuan06/gono/releases/latest)**:

- **Bản cài đặt (Khuyên dùng):** `GonO-x.x.x-Setup.exe` — cài đặt gọn nhẹ, tự tạo lối tắt và hỗ trợ tự động cập nhật trong ứng dụng.
- **Bản chạy ngay (Portable):** `GonO.exe` — tải về mở chạy trực tiếp, không cần cài đặt.

> **Lưu ý khi mở lần đầu trên Windows:** Nếu Windows hiện cảnh báo *"Windows protected your PC"* (SmartScreen), hãy bấm **More info** → **Run anyway**. Cảnh báo này xuất hiện do bộ cài chưa mua chứng chỉ ký số trả phí.

---

## Câu hỏi thường gặp

<details>
<summary><b>Xoá bằng GọnỔ có sợ mất dữ liệu quan trọng không?</b></summary>

Không. GọnỔ không quét tệp hệ thống hay thư mục đồng bộ đám mây. Mọi danh mục đều cho phép bạn kiểm tra chi tiết từng mục trước khi dọn, và mặc định tệp được chuyển vào **Thùng rác (Recycle Bin)** để khôi phục lại nếu cần.
</details>

<details>
<summary><b>Dọn cache trình duyệt có bị đăng xuất tài khoản không?</b></summary>

Không. GọnỔ chỉ xoá bộ nhớ đệm (cache) trình duyệt, **giữ nguyên toàn bộ lịch sử duyệt web, cookie, mật khẩu và phiên đăng nhập**.
</details>

<details>
<summary><b>GọnỔ cập nhật phiên bản mới như thế nào?</b></summary>

Khi có bản mới trên GitHub Releases, ứng dụng sẽ tự động thông báo ngay trong giao diện. Bạn chỉ cần bấm **Cập nhật ngay** để tải và cài đặt tự động.
</details>

---

## Giấy phép & Ghi chú

Phát hành miễn phí cho mục đích sử dụng cá nhân và nội bộ. Xem chi tiết tại tệp `LICENSE`.

> *Ghi chú nhỏ: **GọnỔ** được xây dựng và tinh chỉnh lại dựa trên mã nguồn của dự án **Kleaner**.*
