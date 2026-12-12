# Ex09 – Đổi phòng qua hai hội thoại

Sản phẩm: `app/` (từ `starter-booking-app`). Bản bàn giao: `app/docs/handoff.md`. Ảnh: `evidence/`. Nhật ký: `ai-log.md`.

## Hội thoại 1 – chỉ dựng giao diện, chưa lưu (commit `ba9fefb`)

Đề xuất giao diện: thêm nút **"Đổi phòng"** trên mỗi thẻ ở "Lịch của tôi"; bấm mở form trong thẻ với ô
"Chuyển sang phòng" (không liệt kê phòng hiện tại, có sức chứa), dòng "Giữ nguyên <ngày> · <giờ>", nút "Lưu phòng"/"Đóng".
Lý do: người dùng đang ở đúng chỗ thấy lịch của mình, cùng kiểu với "Đổi giờ" sẵn có, không cần màn mới.

Nút "Lưu phòng" lúc này cố ý **không lưu** và nói rõ "Chưa lưu được…" để không ai tưởng đã xong.

| Đã thử | Kết quả | Bằng chứng |
|---|---|---|
| Mở form đổi phòng | Đúng phòng gợi ý, đúng "Giữ nguyên" | `ex09-01-giao-dien-doi-phong.png` |
| Chọn Phòng Trúc, bấm "Lưu phòng" | Hiện "Chưa lưu được…" | `ex09-02-chua-luu.png` |
| Dữ liệu trước/sau | Giống hệt (chưa lưu – đúng phạm vi) | `ex09-00`, `ex09-03` |

## Bản bàn giao

`docs/handoff.md` có: mục tiêu, **hai quy tắc nghiệp vụ** (đổi phòng = hủy + tạo mới; phòng đích bận → lỗi, lịch cũ giữ
nguyên), "Đã xong" kèm **đã thử gì**, "Còn lại" (API `PATCH /api/bookings/:id/move` + nối giao diện), "Cách kiểm"
cho thành công, trùng, và phòng đích chỉ có lịch đã hủy.

## Hội thoại 2 – chỉ giao "đọc bản bàn giao rồi làm tiếp"

Kiểm trên giao diện, dữ liệu mẫu sạch:

| Trường hợp | Thao tác | Kết quả | Dữ liệu (`show:bookings`) |
|---|---|---|---|
| Thành công | "Demo cho khách" (id 2, Phòng Mai, 15/12 14:00–15:30) → Phòng Sen | Thẻ đổi thành Phòng Sen, giờ giữ nguyên; F5 vẫn vậy (`ex09-11`, `ex09-12`) | 3 → 4 dòng: id 2 vẫn room_id 3, có `cancelled_at`; id 4 room_id 1, cùng ngày giờ (`ex09-10`, `ex09-13`) |
| Trùng | Đặt "Họp 13h" Phòng Sen 14/12 13:00–14:00 (id 5) → chuyển sang Phòng Trúc (Hà có 13:30–14:30) | Form báo "Phòng đã có người đặt trong giờ này", lịch vẫn ở Phòng Sen (`ex09-14`, `ex09-15`) | Vẫn 5 dòng, id 5 room_id 1, `cancelled_at` null – lịch cũ giữ nguyên (`ex09-16`) |

Agent hội thoại 2 còn kiểm bằng API: 400 (thiếu/sai phòng, cùng phòng), 404, và chuyển vào phòng chỉ có lịch đã hủy → 200.
`npm run build` sạch.
