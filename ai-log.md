# Nhật ký giao việc (Bài 11 — Đặt điểm dừng)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Phân tích 2 cách chia lô cho 6 task trong `docs/plans/attendees.md`, chọn cách chia theo rủi ro. | Đề xuất Cách A (`[1,2,3] \| [4,5,6]`) và Cách B (`[1] \| [2,3] \| [4,5,6]`). | So sánh số lần kiểm, phạm vi lan lỗi và thời điểm thấy web đổi trong `answers.md`. |
| 2 | Thực hiện lô đầu (Task 1 — migration `attendees`) và kiểm với dữ liệu cũ. | Thêm cột `attendees` an toàn bằng `ALTER TABLE`, không ảnh hưởng 3 lịch cũ. | Kiểm `PRAGMA table_info(bookings)` và dữ liệu cũ nguyên vẹn. |

## 2. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán
- Lệch gì: Plan gốc không có điểm dừng sau Task 1 (task có rủi ro làm hỏng DB cũ).
- Đã xử lý và kiểm lại ra sao: Cập nhật `docs/plans/attendees.md` chèn Điểm dừng 1 ngay sau Task 1.
