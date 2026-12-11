# Đối chiếu & Sửa màn "Lịch của tôi" (`ex01/app`)

Tài liệu đối chiếu: [docs/design-decisions.md](app/docs/design-decisions.md)

## Bảng đối chiếu 5 quyết định thiết kế

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (theo `docs/design-decisions.md`) | Trạng thái sau sửa |
| --- | --- | --- | --- | --- |
| 1 | Ngày và giờ hiển thị | Ngày dạng ISO `2026-12-14`, giờ dạng `09:00 - 10:00` (dấu gạch nối có khoảng trắng) | Ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"` (en-dash `–` không khoảng trắng) | Đã sửa trong `app/src/MyBookings.jsx` (`formatBookingDate` và `${booking.startTime}–${booking.endTime}`) |
| 2 | Kiểu danh sách | Bảng (`<table className="booking-table">`) | Thẻ (`<div className="booking-list">` với `<article className="booking-card">`) | Đã sửa trong `app/src/MyBookings.jsx` và xóa CSS `.booking-table` ở `app/src/styles.css` |
| 3 | Màu chính & bo góc nút | Nút hủy `.btn-cancel` dùng màu xanh `#1d4ed8` và `border-radius: 2px` | Màu chính `#b3121b` (`var(--primary)`), nút bo góc `8px` | Đã xóa `.btn-cancel` ở `app/src/styles.css`, dùng `.btn-primary` / `.btn-secondary` với `border-radius: 8px` |
| 4 | Xác nhận hủy lịch | Bấm nút `"Hủy"` gọi `PATCH /api/bookings/:id/cancel` ngay lập tức, không có xác nhận | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm nút `"Không"`), không dùng `confirm()` | Đã sửa trong `app/src/MyBookings.jsx` với state `confirmingId` |
| 5 | Trạng thái không có lịch nào | Chỉ hiện `<p>Không có dữ liệu.</p>` | Hiện lời nhắn trong `.empty-state` và nút `"Đặt phòng"` chuyển sang màn Đặt phòng | Đã sửa trong `app/src/MyBookings.jsx` dùng prop `onBookRoom` |
