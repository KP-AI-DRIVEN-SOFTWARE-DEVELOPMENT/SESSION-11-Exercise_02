# Plan: Ghi số người dự (`attendees`) và kiểm sức chứa phòng

## Sáu task gốc (chưa có điểm dừng)
1. **Task 1 (Dữ liệu):** Thêm cột `attendees INTEGER` vào bảng `bookings` trong `server/db.js` kèm migration an toàn cho DB cũ.
2. **Task 2 (API validate):** Kiểm tra `attendees` là số nguyên dương và `<= rooms.capacity` trong `POST /api/bookings`.
3. **Task 3 (API đọc/giữ nguyên):** Trả `attendees` ở `GET /api/bookings`, giữ nguyên khi đổi giờ (`PATCH /api/bookings/:id/reschedule`).
4. **Task 4 (UI Form):** Thêm ô nhập `Số người dự` vào `src/BookingForm.jsx`.
5. **Task 5 (UI Danh sách):** Hiện số người dự trên thẻ lịch ở `src/MyBookings.jsx`.
6. **Task 6 (Kiểm tra tổng thể):** Chạy test với DB cũ và test vượt sức chứa trên web.

## Điểm dừng đã chốt (chia theo rủi ro — 3 lô)
- **Điểm dừng 1 (sau Task 1):** Rủi ro cao nhất vì động vào schema SQLite thật (`data.db`). Kiểm bằng DB cũ tạo từ commit gốc.
- **Điểm dừng 2 (sau Task 2 & Task 3):** Kiểm toàn bộ hợp đồng API (nhận hợp lệ, từ chối vượt sức chứa `400`, giữ nguyên `attendees` khi đổi giờ).
- **Điểm dừng 3 (sau Task 4, Task 5 & Task 6):** Nhìn thấy thay đổi trên web và bấm thử đầy đủ luồng người dùng.
