# v0.0.23 · 2026-10-18

**Full Changelog**: https://github.com/hongducdev/booxbook.koplugin/compare/v0.0.21...v0.0.23

# v0.0.21 · 2026-10-12

## Có gì mới trong BooxBook v0.0.21

### 1. “Đang đọc dở” — Đưa lên hàng đầu menu chính
- Gom mọi bộ truyện đang đọc (truyện chữ và truyện tranh), sắp xếp theo lần đọc gần nhất.
- Mỗi dòng hiển thị: **Tên truyện · Chương/tập đang dở · [Phần trăm %]**, kèm ngày đọc gần nhất ở bên phải.
- **Một chạm mở lại đúng file/chương đang đọc dở**, không mất công tìm lại trong thư viện.
- Hoạt động 100% in-memory (giới hạn trần 30 mục), không sinh I/O quét đĩa nên menu mở tức thì trên thiết bị E-ink.
- Tự động dọn lịch sử cũ khi ghi (trần lưu trữ 200 bộ) để file cài đặt luôn gọn nhẹ.
- Xử lý an toàn khi file đã bị dọn (chế độ đọc tạm / dọn dẹp): báo câu đọc được và giữ nguyên menu thay vì lỗi trình đọc.

### 2. Hỗ trợ Quản lý cử chỉ KOReader (Gesture management)
- Đăng ký 2 hành động toàn cục mới vào hệ thống Cử chỉ KOReader:
  - **BooxBook: mở menu chính** (`booxbook_open_menu`)
  - **BooxBook: mở Đang đọc dở** (`booxbook_reading_history`)
- Cho phép người dùng vào **Cài đặt thiết bị → Quản lý cử chỉ (Gesture management)** để gán thao tác vuốt/chạm bất kỳ (ví dụ vuốt 2 ngón lên, chạm góc...) mở nhanh BooxBook ngay cả khi đang đọc sách.

---

### Cài đặt:
1. Tải file `booxbook.koplugin.zip` đính kèm bên dưới.
2. Giải nén vào thư mục `koreader/plugins/` trên máy đọc sách/điện thoại (thành `koreader/plugins/booxbook.koplugin/`).
3. Khởi động lại KOReader.

**Full Changelog**: https://github.com/hongducdev/booxbook.koplugin/compare/v0.0.19...v0.0.21

# v0.0.19 · 2026-09-20

**Full Changelog**: https://github.com/hongducdev/booxbook.koplugin/compare/v0.0.18...v0.0.19

# v0.0.18 · 2026-09-20

**Full Changelog**: https://github.com/hongducdev/booxbook.koplugin/compare/v0.0.17...v0.0.18

# v0.0.17 · 2026-09-20

**Full Changelog**: https://github.com/hongducdev/booxbook.koplugin/compare/v0.0.16...v0.0.17
