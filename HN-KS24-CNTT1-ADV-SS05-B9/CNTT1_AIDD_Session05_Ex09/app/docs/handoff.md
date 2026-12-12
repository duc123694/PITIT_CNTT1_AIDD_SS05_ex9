# Bàn giao: đổi phòng (giữ nguyên giờ)

Hội thoại 1 chỉ dựng giao diện, **chưa lưu**. Hội thoại 2 đọc bản này rồi làm phần lưu.

## Mục tiêu

Phòng Mai sắp sửa máy chiếu. Người dùng chuyển một lịch của mình sang phòng khác, **giữ nguyên ngày và giờ**,
ngay ở màn "Lịch của tôi".

## Quy tắc nghiệp vụ (đã chốt – không được bỏ)

1. **Đổi phòng không sửa dòng cũ**: đánh dấu hủy lịch cũ (`cancelled_at` = thời điểm đổi, ISO) và **tạo lịch mới**
   cùng `owner`, `title`, `date`, `start_time`, `end_time`, với `room_id` mới. Hai bước trong một transaction.
2. **Phòng đích đã có người trong giờ đó thì báo lỗi, lịch cũ giữ nguyên**: trả 409
   `{"error": "Phòng đã có người đặt trong giờ này"}`, không hủy dòng cũ, không tạo dòng mới.
   "Có người" = lịch đang hiệu lực (`cancelled_at IS NULL`) cùng phòng đích, cùng ngày, giờ giao nhau
   (`start_time < endMới AND end_time > startMới`, cùng công thức đang dùng khi đặt phòng).

## Đã xong (hội thoại 1) – và đã thử gì

Sửa `src/MyBookings.jsx`, `src/styles.css`:
- Mỗi lịch có nút **"Đổi phòng"** cạnh "Đổi giờ", "Hủy lịch".
- Bấm → mở form ngay trong thẻ: ô chọn **"Chuyển sang phòng"** (lấy từ `GET /api/rooms`, **không liệt kê phòng hiện tại**,
  có sức chứa), dòng "Giữ nguyên <ngày> · <giờ>", nút "Lưu phòng" và "Đóng".
- Mỗi lúc chỉ mở một form (đổi giờ / đổi phòng / xác nhận hủy).
- `saveRoomChange` hiện **chưa gọi API**: chưa chọn phòng → "Vui lòng chọn phòng muốn chuyển đến."; đã chọn →
  "Chưa lưu được: chức năng lưu đổi phòng đang làm." (để không ai tưởng đã lưu).

Đã thử (ngày 11/12/2026, dữ liệu mẫu):
- `npm run build` sạch.
- Mở "Lịch của tôi", bấm "Đổi phòng" ở "Họp nhóm tuần" (Phòng Sen): danh sách phòng chỉ có Phòng Trúc, Phòng Mai;
  dòng "Giữ nguyên Thứ Hai, 14/12 · 09:00–10:00" đúng (`evidence/ex09-01-giao-dien-doi-phong.png`).
- Chọn Phòng Trúc rồi bấm "Lưu phòng" → hiện "Chưa lưu được…", form vẫn mở (`evidence/ex09-02-chua-luu.png`).
  (Trường hợp chưa chọn phòng chỉ đọc code, chưa bấm thử.)
- `npm run show:bookings` trước/sau thao tác giống hệt: **chưa có gì được lưu**, đúng phạm vi hội thoại 1
  (`evidence/ex09-00-du-lieu-truoc.png`, `ex09-03-du-lieu-khong-doi.png`).

## Hội thoại 2 – đã xong (11/12/2026)

- `PATCH /api/bookings/:id/move` và `saveRoomChange` gọi API: làm theo đúng mục dưới. Đã thử trên giao diện với dữ liệu mẫu:
  chuyển "Demo cho khách" Phòng Mai → Phòng Sen thành công, F5 vẫn Phòng Sen, `show:bookings` id 2 hủy + id 4 mới
  (`evidence/ex09-10` → `ex09-13`); chuyển lịch Phòng Sen 13:00–14:00 sang Phòng Trúc (Hà 13:30–14:30) → báo
  "Phòng đã có người đặt trong giờ này", không thêm dòng (`ex09-14` → `ex09-16`).
- Không còn việc dở cho tính năng đổi phòng.

## Còn lại (hội thoại 2) – bản giao gốc

1. Server `server/index.js`: thêm `PATCH /api/bookings/:id/move`, body `{roomId}`.
   - 400: thiếu `roomId`, phòng không tồn tại, hoặc `roomId` trùng phòng hiện tại.
   - 404: không có lịch đang hiệu lực với id đó.
   - 409: trùng ở phòng đích (quy tắc 2).
   - 200 `{ok: true, booking}`: `booking` là lịch mới, cùng dạng với `GET /api/bookings` (dùng `BOOKING_SELECT`).
   - Làm giống nhánh `reschedule` đang có (transaction, `cancelled_at`).
2. Giao diện: `saveRoomChange` gọi API trên; thành công → thay lịch cũ bằng `booking` mới (id mới, tên phòng mới), đóng
   form; lỗi → hiện `error` trong form, giữ form mở. Bỏ câu "Chưa lưu được…".

## Cách kiểm (tắt server, xóa `server/data.db`, chạy lại → dữ liệu mẫu)

Dữ liệu mẫu: id 1 Nam "Họp nhóm tuần" Phòng Sen 14/12 09:00–10:00; id 2 Nam "Demo cho khách" Phòng Mai 15/12
14:00–15:30; id 3 Hà "Phỏng vấn" Phòng Trúc 14/12 13:30–14:30.

1. **Thành công**: chuyển id 2 (Phòng Mai) sang Phòng Sen.
   - Màn hình: "Demo cho khách" thành Phòng Sen, vẫn 15/12 14:00–15:30; F5 vẫn vậy.
   - `show:bookings`: 4 dòng; id 2 còn Phòng Mai (room_id 3) và có `cancelled_at`; id 4 room_id 1, cùng giờ, `cancelled_at` null.
2. **Trùng**: Hà đang có Phòng Trúc 14/12 13:30–14:30. Đặt cho Nam Phòng Sen 14/12 13:00–14:00 (id 5), rồi chuyển id 5
   sang Phòng Trúc.
   - Màn hình báo "Phòng đã có người đặt trong giờ này", lịch vẫn ở Phòng Sen.
   - `show:bookings`: không thêm dòng, id 5 `cancelled_at` vẫn null.
3. Chuyển sang phòng chỉ có lịch **đã hủy** cùng giờ (ví dụ chuyển id 4 về Phòng Mai, nơi id 2 đã hủy) → thành công.
4. `npm run build` sạch.
