# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt phòng từ hôm nay đến hết ngày thứ 14 kể từ hôm nay (**tính cả** ngày thứ 14); từ chối ngày đã qua và ngày sau ngày thứ 14; kiểm tra ở cả máy chủ (`POST /api/bookings`) và màn Đặt phòng; lời báo khi vượt giới hạn phải ghi rõ ngày xa nhất còn đặt được.
- Không làm: màn quản trị để đổi số ngày; hạn mức theo người; duyệt ngoại lệ.

## Hành vi
- Xác định `"hôm nay"` theo ngày địa phương của máy chủ (`YYYY-MM-DD`).
- Đặt ngày từ `hôm nay` đến hết `hôm nay + 14 ngày` (**tính cả** ngày thứ 14): hợp lệ.
- Đặt ngày quá xa (`> hôm nay + 14 ngày`): máy chủ (`POST /api/bookings`) từ chối với HTTP `400` và giao diện hiển thị lời báo ghi rõ ngày xa nhất còn đặt được (định dạng `DD/MM/YYYY`, ví dụ `"Chỉ được đặt trước tối đa 14 ngày (đến hết ngày DD/MM/YYYY)"`).
- Đặt ngày đã qua (`< hôm nay`): máy chủ (`POST /api/bookings`) từ chối với HTTP `400` và giao diện hiển thị lời báo rõ ràng (`"Không thể đặt phòng cho ngày đã qua"`).
- Lịch đã đặt từ trước còn hiệu lực (kể cả xa hơn 14 ngày) được **giữ nguyên**, không bị hủy.

## Trường hợp biên
- Ngày hôm nay (ngày thứ 0): đặt được.
- Ngày cuối cùng (ngày thứ 14 kể từ hôm nay): **tính cả** ngày thứ 14 là đặt được; từ ngày thứ 15 trở đi bị từ chối.
- Nơi kiểm tra: **máy chủ bắt buộc phải kiểm tra và từ chối** (`POST /api/bookings`), không chỉ chặn trên màn Đặt phòng; giao diện kiểm tra bổ sung để báo sớm.
- Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`): với lịch có `date >= hôm nay` (kể cả lịch đặt trước xa hơn 14 ngày) không bị chặn bởi giới hạn 14 ngày vì ngày không đổi; không cho đổi giờ đối với lịch của ngày đã qua (`date < hôm nay`, máy chủ từ chối `400`).
- Múi giờ & định dạng: `"hôm nay"` tính theo ngày địa phương máy chủ (`YYYY-MM-DD`) để không lệch ngày quanh nửa đêm UTC; ngày xa nhất trong thông báo lỗi hiển thị dạng `DD/MM/YYYY`.

## Tiêu chí nghiệm thu
1. Đặt phòng cho ngày hôm nay (ngày thứ 0 theo ngày địa phương máy chủ) qua màn Đặt phòng và qua `POST /api/bookings` đều thành công.
2. Đặt phòng cho đúng ngày thứ 14 kể từ hôm nay (`hôm nay + 14 ngày`) qua màn Đặt phòng và qua `POST /api/bookings` đều thành công.
3. Đặt phòng cho ngày thứ 15 kể từ hôm nay trở đi (`> hôm nay + 14 ngày`), cả khi thao tác trên màn Đặt phòng lẫn khi gọi trực tiếp `POST /api/bookings`, đều bị máy chủ từ chối với HTTP `400` và lời báo hiển thị rõ ngày xa nhất còn đặt được (định dạng `DD/MM/YYYY`).
4. Đặt phòng cho ngày đã qua (`< hôm nay`), cả trên màn Đặt phòng lẫn khi gọi trực tiếp `POST /api/bookings`, đều bị máy chủ từ chối với HTTP `400` và hiển thị lời báo `"Không thể đặt phòng cho ngày đã qua"`.
5. Các lịch đã đặt từ trước còn hiệu lực có ngày xa hơn 14 ngày vẫn được giữ nguyên trong hệ thống, không bị hủy.
6. Gọi `PATCH /api/bookings/:id/reschedule` để đổi giờ một lịch đã có với `date >= hôm nay` (kể cả lịch đặt sẵn xa hơn 14 ngày) vẫn thành công; đổi giờ một lịch của ngày đã qua (`date < hôm nay`) bị máy chủ từ chối với HTTP `400`.
7. Không có màn quản trị để thay đổi số ngày giới hạn đặt phòng trước.
