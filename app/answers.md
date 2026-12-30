# Báo cáo bài tập ex02 — Một yêu cầu hỏng làm cả web tắt

## 1. Tái hiện lỗi trước khi sửa

Khởi chạy `server/index.js` với CSDL tạm và gửi các dữ liệu sai vào các đường đặt lịch, hủy lịch và đổi giờ (bằng chứng chi tiết: [evidence/before-fix.txt](evidence/before-fix.txt)):

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? | Lỗi ở cửa sổ máy chủ |
|---:|---|---|---|---|---|
| 1 | Đặt lịch (`POST /api/bookings`) | `{bad` | Không trả lời (`ECONNRESET`) | Không | `SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)` |
| 2 | Đặt lịch (`POST /api/bookings`) | `(trống)` | Không trả lời (`ECONNRESET`) | Không | `SyntaxError: Unexpected end of JSON input` |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | Không trả lời (`ECONNRESET`) | Không | `TypeError: Cannot destructure property 'roomId' of 'body' as it is null.` |
| 4 | Đặt lịch (`POST /api/bookings`) | `{} (thiếu trường)` | `400 {"error":"Thông tin chưa hợp lệ"}` | Có | — |
| 5 | Đặt lịch (`POST /api/bookings`) | `[] (mảng)` | `400 {"error":"Thông tin chưa hợp lệ"}` | Có | — |
| 6 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{bad` | Không trả lời (`ECONNRESET`) | Không | `SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)` |
| 7 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `(trống)` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Có | — |
| 8 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `null` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Có | — |
| 9 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{} (thiếu scope)` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Có | — |
| 10 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có | — |
| 11 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | `null` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | Có | — |

## 2. Nguyên nhân và cách sửa

- **Nguyên nhân:** `POST /api/bookings` và `PATCH|POST /api/bookings/:id/cancel` gọi thẳng `JSON.parse(raw)` không có `try/catch` trong hàm `async` của `createServer(...)`. Khi gặp JSON hỏng/trống phát sinh `SyntaxError` (hoặc `null` trên `POST /api/bookings` phát sinh `TypeError` khi destructuring), promise bị reject không được bắt làm cả tiến trình Node.js thoát với mã `1`.
- **Cách sửa:**
  1. Viết trước 3 test trượt trong `tests/safety.api.test.js` kiểm tra `{bad`, body trống, `null`, `[]`, `{}` và gọi `/api/health` sau mỗi lần.
  2. Thêm helper `readJsonBody(request, {allowEmpty})` trong `server/index.js`: bắt lỗi `JSON.parse`, từ chối mọi body không phải object thuần (`null`, mảng, chuỗi, số...) và trả `400 {"error":"Dữ liệu không hợp lệ"}`.
  3. Áp dụng đồng bộ cho cả 3 đường: `POST /api/bookings`, `PATCH|POST /api/bookings/:id/cancel` (`allowEmpty: true` để giữ tương thích body rỗng tùy chọn), và `PATCH /api/bookings/:id/reschedule`.

## 3. Kiểm lại đúng các dữ liệu sau khi sửa

Toàn bộ `node --test` đạt **29/29 pass** (bằng chứng: [evidence/test-after-fix.txt](evidence/test-after-fix.txt) và [evidence/after-fix.txt](evidence/after-fix.txt)).

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
|---:|---|---|---|---|
| 1 | Đặt lịch (`POST /api/bookings`) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 2 | Đặt lịch (`POST /api/bookings`) | `(trống)` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 4 | Đặt lịch (`POST /api/bookings`) | `{} (thiếu trường)` | `400 {"error":"Thông tin chưa hợp lệ"}` | Có |
| 5 | Đặt lịch (`POST /api/bookings`) | `[] (mảng)` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 6 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 7 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `(trống)` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Có |
| 8 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `null` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 9 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{} (thiếu scope)` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` | Có |
| 10 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
| 11 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | `null` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có |
