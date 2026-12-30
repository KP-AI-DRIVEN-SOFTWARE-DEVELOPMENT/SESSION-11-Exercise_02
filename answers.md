# Phân tích điểm dừng cho 6 task — Bài 11 (`attendees`)

## 1. So sánh hai cách chia lô

| Tiêu chí | Cách A: Chia đều (2 lô × 3 task: `[1,2,3]` \| `[4,5,6]`) | Cách B: Chia theo rủi ro (3 lô: `[1]` \| `[2,3]` \| `[4,5,6]`) |
| :--- | :--- | :--- |
| **Số lần phải kiểm** | 2 lần | 3 lần |
| **Lỗi ở Task 1 lan sang đâu** | Lan sang cả Task 2 và Task 3 (cùng dựa vào cột `attendees`), phải sửa lại cả 3 task | **Chặn ngay sau Task 1**, chưa kịp ảnh hưởng API hay UI |
| **Lúc nhìn thấy web đổi** | Sau lô 2 (Task 6) | Sau lô 3 (Task 6), nhưng backend đã chắc chắn đúng từ lô 2 |

## 2. Cách đã chọn
- **Chọn Cách B (`[1]` | `[2,3]` | `[4,5,6]`)** vì Task 1 thay đổi schema SQLite — đây là task rủi ro cao nhất (có thể làm hỏng dữ liệu lịch cũ). Chặn lỗi ngay sau Task 1 tốn thêm 1 điểm dừng nhưng an toàn hơn nhiều.

## 3. Kiểm thử từng điểm dừng
- **Điểm dừng 1 (lô đầu — Task 1):** kiểm `PRAGMA table_info(bookings)` có cột `attendees`, chạy bản mới trên đúng tệp `server/data.db` tạo từ commit gốc.
- **Điểm dừng 2 (Task 2–3):** gọi `POST /api/bookings` với số người > `capacity` → bị từ chối `400`; gọi hợp lệ → lưu đúng; đổi giờ → giữ nguyên `attendees`.
- **Điểm dừng 3 (Task 4–6):** mở web thấy ô nhập `Số người dự`, hiện số người trên thẻ lịch, báo lỗi rõ khi vượt sức chứa.

## 4. Kết quả thử với dữ liệu cũ (`server/data.db`)
- Bản gốc tạo 3 lịch đặt cũ trong `server/data.db` (chưa có cột `attendees`).
- Khi chạy bản mới trên đúng tệp `server/data.db` đó, migration `ALTER TABLE bookings ADD COLUMN attendees INTEGER` chạy an toàn, **giữ nguyên cả 3 lịch cũ** và không lỗi.

## 5. Điều chỉnh plan sau lô đầu
- Tách rõ bước kiểm migration DB cũ vào **Điểm dừng 1** trước khi sang Task 2.
