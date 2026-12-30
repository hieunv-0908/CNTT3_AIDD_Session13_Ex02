# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Làm bài tập ex02: tái hiện các dữ liệu sai làm sập máy chủ (`SyntaxError`, `TypeError`), viết test trượt trước, sau đó sửa mọi đường cùng kiểu lỗi trong `server/index.js`, kiểm lại bảng trước/sau và tạo `answers.md`, `ai-log.md`, `evidence/`. | Tái hiện 11 trường hợp (4 ca làm sập server với exit code 1), lưu `evidence/before-fix.txt`; viết 3 test trượt trong `tests/safety.api.test.js` (5 pass / 3 fail); thêm helper `readJsonBody` trong `server/index.js` cho cả 3 endpoint `POST /api/bookings`, `cancel`, `reschedule`; chạy lại đạt 29/29 test pass và 11/11 request đều giữ server sống. | Đọc diff `server/index.js` và `tests/safety.api.test.js`, xem log test trước/sau và đối chiếu bảng kết quả trong `answers.md` với `evidence/before-fix.txt` và `evidence/after-fix.txt`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện lỗi lệch logic trong phần sửa JSON parsing. Tuy nhiên, trên Windows PowerShell lệnh `npm test` bị chặn bởi ExecutionPolicy (`npm.ps1`), nên agent chạy bằng `node --test` (cùng lệnh trong `package.json`).
- Phát hiện bằng cách nào: Quan sát output lỗi `PSSecurityException` ở lần chạy lệnh đầu tiên.
- Đã xử lý và kiểm lại ra sao: Chạy trực tiếp `node --test` để xác nhận đủ 26/26 test gốc pass, 5/8 test safety pass (3 test mới fail trước khi sửa), và 29/29 test pass sau khi sửa. Ngoài ra kiểm tra lại bằng script probe gửi trực tiếp HTTP request vào tiến trình `node server/index.js`.
