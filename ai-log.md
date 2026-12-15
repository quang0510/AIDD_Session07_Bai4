# Nhật ký giao việc (`ex04`)

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Chỉ đọc hai tệp team-answers.md và specs/booking-window.md (ở hội thoại mới). Đối chiếu từng câu trong booking-window.md với team-answers.md theo quy tắc: "Spec không được đổi, thêm hoặc bỏ ngỏ điều nào đã chốt; đồng thời kiểm tra các chỗ còn thiếu hoặc tự suy đoán."` | Trả về 11 nhận xét theo từng dòng của `booking-window.md` (dòng 4, 7, 8, 9, 12, 13, 16, 17, 18, 21, 22) kèm phân loại và giải thích. | Đối chiếu với bảng tự rà soát ở `docs/ra-soat-spec.md`; ghi nhận chỗ agent tìm thêm (dòng 8 thiếu "Không làm màn quản trị", dòng 12 thiếu khẳng định "Hôm nay đặt được", dòng 21 quá chung chung) và chỗ agent bỏ sót/báo nhầm (bỏ sót mốc giờ địa phương/định dạng ngày và rủi ro đổi giờ ngày đã qua; báo nhầm dòng 4 phần Vấn đề và dòng 8 phần Không làm). |
| 2 | `Sửa duy nhất tệp ex04/docs/specs/booking-window.md (không sửa code hay tệp khác) theo đúng các điều đã chốt trong team-answers.md và các quyết định tự chốt: giữ 5 mục, chốt 14 ngày tính cả ngày 14, từ chối ngày đã qua và ngày 15+ tại cả máy chủ (400) lẫn màn Đặt phòng, lời báo ghi rõ ngày xa nhất DD/MM/YYYY, giữ nguyên lịch đặt trước >14 ngày, không làm màn quản trị, chốt quy tắc đổi giờ và múi giờ địa phương.` | Cập nhật duy nhất `docs/specs/booking-window.md` thành 31 dòng với đầy đủ 5 mục và 7 tiêu chí nghiệm thu đo được; không sửa tệp nào khác. | Đọc lại toàn bộ 31 dòng `docs/specs/booking-window.md`, đối chiếu từng dòng với `docs/team-answers.md` và `docs/ra-soat-spec.md`; kiểm tra danh sách tệp trong `ex04` xác nhận không có tệp code nào bị tạo hay sửa. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`) | Cho phép đổi giờ nếu `date >= hôm nay` (kể cả lịch đặt trước > 14 ngày); từ chối (`400`) nếu `date < hôm nay` | Bảo toàn cam kết giữ nguyên lịch cũ > 14 ngày nhưng không cho sửa lịch quá khứ, nhất quán với quy tắc "Ngày đã qua thì không". |
| Mốc tính `"hôm nay"` và định dạng ngày trong lời báo | Tính `"hôm nay"` theo ngày địa phương máy chủ (`YYYY-MM-DD`); lời báo ghi ngày xa nhất dạng `DD/MM/YYYY` | Tránh lệch 1 ngày quanh nửa đêm UTC và giúp người dùng đọc rõ ngay ngày xa nhất còn đặt được. |
| Mục `Không làm: hạn mức theo người; duyệt ngoại lệ.` | Giữ nguyên và bổ sung `màn quản trị để đổi số ngày` | Chặn agent tự suy đoán mở rộng phạm vi ngoài spec khi chuyển sang bước viết code. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Ở bản spec đầu tiên trước khi sửa (`booking-window.md` ban đầu), agent đã **đổi** giới hạn 14 ngày thành một tháng, **bỏ ngỏ** chuyện giữ/hủy lịch cũ và tính hay không tính ngày cuối, **tự thêm** gợi ý màn quản trị trái với `team-answers.md`, và **thiếu** yêu cầu kiểm tra tại máy chủ cùng nội dung lời báo ngày xa nhất. Ngoài ra ở Lần 1 (duyệt spec ở hội thoại mới), agent duyệt độc lập đã báo nhầm cả dòng 4 (`## Vấn đề`) và dòng 8 (`Không làm`) là lỗi tự thêm, đồng thời bỏ sót mốc giờ địa phương và trường hợp đổi giờ lịch của ngày đã qua.
- **Phát hiện bằng cách nào:** Tự lập bảng đối chiếu trước khi gọi agent, sau đó đối chiếu chéo kết quả của agent duyệt hội thoại mới với `team-answers.md` và cấu trúc `starter-booking-app`.
- **Đã xử lý và kiểm lại ra sao:** Chốt dứt khoát mọi điểm còn mở trong `docs/ra-soat-spec.md`, giao agent sửa lại toàn bộ `docs/specs/booking-window.md` (31 dòng) rồi đọc kiểm tra lại từng dòng xác nhận spec sạch và không đụng tới mã nguồn.
