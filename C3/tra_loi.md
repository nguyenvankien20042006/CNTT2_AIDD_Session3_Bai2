# Trả lời bài C3

## 1. Kết quả lệnh so trước khi sửa
Chạy trong Git Bash tại thư mục `C3/todo-c3`:
```bash
node src/app.js 2026-12-11 | diff ban_luu.txt -
```
Kết quả in ra (mã thoát `1`):
```text
11c11
< Sắp đến hạn (thứ Bảy – thứ Hai):
---
> Sắp đến hạn (thứ Bảy - thứ Hai):
```
Báo cáo riêng của Bình trước khi sửa cũng có dấu gạch nối thường `-` ở dòng tiêu đề `Sắp đến hạn (thứ Bảy - thứ Hai):`.

## 2. Dòng đã sửa
Trong tệp `src/report.js`, dòng 24 (định nghĩa hằng `SOON_TITLE` dùng chung):
- **Trước khi sửa:**
  ```js
  const SOON_TITLE = 'Sắp đến hạn (thứ Bảy - thứ Hai):';
  ```
  (Agent đã đổi nhầm dấu gạch nối dài `–` (en-dash, U+2013) thành dấu gạch nối ngắn `-` (hyphen-minus, U+002D)).
- **Sau khi sửa:**
  ```js
  const SOON_TITLE = 'Sắp đến hạn (thứ Bảy – thứ Hai):';
  ```
  Giữ nguyên phần dùng chung (`line` và `SOON_TITLE`) mà agent đã gom.

## 3. Kết quả lệnh so sau khi sửa
Chạy lại trong Git Bash tại thư mục `C3/todo-c3`:
```bash
node src/app.js 2026-12-11 | diff ban_luu.txt -
```
Kết quả: không in gì (mã thoát `0`).

Kiểm tra thêm báo cáo riêng của Bình (`node src/app.js 2026-12-11 Bình`):
```text
Báo cáo tuần của Bình đến 11/12/2026
Quá hạn: 0
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
```
Đúng với bản trước khi giao việc (`–` đã được khôi phục).
