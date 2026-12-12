# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (hội thoại 1, Claude Code) | Dán nguyên đề "S05 Bài 09 – Đổi phòng qua hai hội thoại": hội thoại 1 tự đề xuất giao diện, chỉ dựng giao diện, chưa lưu; rồi viết `docs/handoff.md` có quy tắc mục 3 và ghi "đã xong" đã thử gì. | Nút "Đổi phòng" + form trong thẻ (`MyBookings.jsx`, `styles.css`), `saveRoomChange` không gọi API; viết handoff. | Build sạch; chụp form (`ex09-01`, `ex09-02`); `show:bookings` trước/sau giống hệt (`ex09-00`, `ex09-03`). Đọc lại handoff: có đủ 2 quy tắc, "đã xong" ghi rõ đã thử gì. Bỏ một câu "đã thử khi chưa chọn phòng" vì thật ra chưa bấm thử – chỉ ghi điều có bằng chứng. |
| 2 (hội thoại 2 – mới) | "Dự án ở thư mục D:\ADV\SS05\submission\TenLop_AIDD_Session05_Ex09\app (đã npm install). Đọc docs/handoff.md rồi làm tiếp theo bản bàn giao. Chạy server bằng `node server/index.js` (cổng 5191) ở nền, tắt đúng tiến trình đó khi xong; không commit git. Báo lại: đã sửa file nào, kết quả từng bước kiểm (dán output npm run show:bookings)." | Thêm `PATCH /api/bookings/:id/move` (400/404/409, transaction hủy + tạo mới); `saveRoomChange` gọi API, thay thẻ bằng lịch mới, hiện lỗi trong form. Báo kiểm bằng curl đạt; nói rõ chưa kiểm giao diện. | Đọc diff server (kiểm trùng lọc `cancelled_at IS NULL`, dùng đúng giờ cũ); xóa `data.db`, tự bấm trên giao diện cả thành công và trùng, chụp dữ liệu (`ex09-10` → `ex09-16`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: agent hội thoại 2 không kiểm trên giao diện (chỉ curl) và **không cập nhật `docs/handoff.md`** – mục "Còn lại" vẫn như việc chưa làm. Ngoài ra lần đầu mình tự động chụp trường hợp trùng bị lỗi (script bấm trước khi danh sách tải xong) – ảnh đó không chứng minh gì nên đã chụp lại.
- Phát hiện bằng cách nào: báo cáo ghi "Chưa thao tác trên giao diện"; `git diff --stat` không có `docs/handoff.md`; script báo `STEP ERROR` và ảnh không có form mở.
- Đã xử lý và kiểm lại ra sao: tự bấm trên giao diện với dữ liệu sạch, tăng thời gian chờ, chụp lại `ex09-15` (form báo lỗi) và `ex09-16` (không thêm dòng, id 5 giữ nguyên); thêm mục "Hội thoại 2 – đã xong" vào handoff kèm bằng chứng.

> Ghi chú: các lời giao ở trên chép nguyên văn nên còn đường dẫn `TenLop_AIDD_Session05_...`; khi nộp, thư mục được đổi tên thành `CNTT1_AIDD_Session05_Ex09`.
