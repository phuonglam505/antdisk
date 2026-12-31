<p align="center">
  <img src="public/antdisk.png" width="128" height="128" alt="AntDisk Logo" />
</p>

<h1 align="center">AntDisk</h1>

<p align="center">
  <strong>Phần mềm phân tích ổ đĩa, dọn dẹp hệ thống an toàn và giám sát phần cứng nhẹ nhàng cho Windows &amp; macOS</strong>
</p>

<p align="center">
  <a href="https://phuonglam505.github.io/antdisk">Trang giới thiệu (Website)</a> ·
  <a href="https://github.com/phuonglam505/antdisk/releases/latest">Tải bản mới nhất (v3.0.3)</a> ·
  <a href="https://github.com/phuonglam505/antdisk/issues">Báo lỗi &amp; Góp ý</a>
</p>

---

## Giới thiệu

**AntDisk** là ứng dụng desktop mã nguồn mở (xây dựng bằng **Rust + Tauri 2 + Vue 3**) giúp bạn phân tích dung lượng ổ đĩa trực quan, dọn dẹp tệp rác an toàn, tìm tệp lớn &amp; tệp trùng lặp chính xác theo nội dung, gỡ cài đặt ứng dụng sạch sẽ, quản lý mục khởi động và theo dõi tài nguyên hệ thống theo thời gian thực.

Ứng dụng hỗ trợ **12 ngôn ngữ** với **Tiếng Việt** và **English** được ưu tiên hàng đầu, giao diện sáng/tối hiện đại, tôn trọng tuyệt đối nguyên tắc an toàn dữ liệu (xem trước trước khi xóa, bảo vệ thư mục hệ thống, không xóa nhầm symlink/reparse point) và hỗ trợ **tự động kiểm tra &amp; tải cập nhật qua GitHub Releases**.

## Hình ảnh minh họa

### 1. Phân tích ổ đĩa trực quan (Treemap)
<p align="center">
  <img src="docs/images/antdisk-analysis.jpg" alt="AntDisk — Phân tích ổ đĩa" width="820" />
</p>

### 2. Dọn dẹp sâu an toàn (220+ quy tắc)
<p align="center">
  <img src="docs/images/antdisk-cleanup.jpg" alt="AntDisk — Dọn dẹp sâu" width="820" />
</p>

### 3. Giám sát phần cứng theo thời gian thực (Khay hệ thống &amp; Cửa sổ nổi)
<p align="center">
  <img src="docs/images/antdisk-monitor.jpg" alt="AntDisk — Giám sát phần cứng" width="820" />
</p>

## Tính năng nổi bật

- **Phân tích ổ đĩa (Disk Analysis):** Quét nhanh dung lượng từng thư mục và ổ đĩa, hiển thị biểu đồ Treemap trực quan, hỗ trợ xuất báo cáo JSON và loại trừ thư mục/tên tệp tùy chọn.
- **Dọn dẹp sâu an toàn (Deep Cleanup):** Hơn 220+ quy tắc dọn dẹp bộ nhớ đệm hệ thống, trình duyệt, ứng dụng và công cụ lập trình (Node.js, Rust, Python, Docker, JetBrains, Xcode...), luôn có bước xem trước và xác nhận rõ ràng.
- **Tìm tệp lớn &amp; Tệp trùng lặp (Large &amp; Duplicate Files):** Phát hiện nhanh các tệp chiếm nhiều dung lượng và các tệp trùng lặp 100% theo mã băm nội dung, hỗ trợ chọn giữ bản sao thông minh.
- **Gỡ cài đặt ứng dụng &amp; Dọn tàn dư (App Uninstaller):** Gỡ bỏ ứng dụng kèm các tệp cấu hình, bộ nhớ đệm và dữ liệu còn sót lại.
- **Bảo vệ quyền riêng tư (Privacy Cleanup):** Xóa lịch sử duyệt web, cookie, phiên làm việc, lịch sử clipboard và nhật ký hoạt động ứng dụng một cách có kiểm soát.
- **Quản lý khởi động &amp; Tối ưu / Bảo trì hệ thống:** Bật/tắt chương trình khởi động cùng Windows/macOS, tinh chỉnh thiết lập hiệu năng và chạy các tác vụ bảo trì hệ thống an toàn.
- **Giám sát phần cứng trên khay hệ thống &amp; Cửa sổ nổi:** Theo dõi CPU, GPU, RAM, ổ đĩa, mạng, nhiệt độ, quạt và nguồn pin ngay trên thanh tác vụ (Taskbar) hoặc cửa sổ nổi gọn nhẹ.
- **Cập nhật tự động qua GitHub Releases:** Tự động kiểm tra `latest.json` và xác thực chữ ký bản phát hành trực tiếp từ `github.com/phuonglam505/antdisk/releases`.

## Tải về &amp; Cài đặt

Tải bộ cài đặt Windows mới nhất tại trang [GitHub Releases](https://github.com/phuonglam505/antdisk/releases/latest) hoặc xem chi tiết tại website: **[phuonglam505.github.io/antdisk](https://phuonglam505.github.io/antdisk)**.

## Giấy phép &amp; Ghi nhận mã nguồn gốc (GPL-3.0)

**AntDisk** được phát hành theo giấy phép **GNU General Public License v3.0 (`GPL-3.0-only`)** — xem toàn văn tại tệp [`LICENSE`](LICENSE) và thông báo tuân thủ tại [`NOTICE`](NOTICE).

Theo quy định của **GPL-3.0 (Mục 5)**:
- **AntDisk** là bản phát triển phái sinh dựa trên mã nguồn mở **MangoDisk** (Copyright © [harry0703](https://github.com/harry0703/MangoDisk), giấy phép `GPL-3.0-only`).
- Các thay đổi chính được thực hiện năm 2026 bởi `phuonglam505`: bổ sung đầy đủ ngôn ngữ Tiếng Việt (ưu tiên Tiếng Việt &amp; English), thiết kế lại thương hiệu/logo **AntDisk**, và tích hợp cơ chế tự động kiểm tra &amp; cập nhật ứng dụng qua GitHub Releases.
- Toàn bộ giấy phép của các thư viện và biểu tượng bên thứ ba được giữ nguyên theo đúng quy định.
