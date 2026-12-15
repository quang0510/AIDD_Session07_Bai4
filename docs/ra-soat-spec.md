# Rà soát spec `booking-window.md` (`ex04`)

Tài liệu đối chiếu:
- Spec gốc: [`specs/booking-window.md`](./specs/booking-window.md)
- Điều đã chốt: [`team-answers.md`](./team-answers.md)

## 1. Bảng tự rà soát trước khi nhờ agent duyệt

| STT | Câu trong spec | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` | đổi điều đã chốt; thiếu | Đổi `"một tháng tới"` thành **tối đa 14 ngày kể từ hôm nay (tính cả ngày thứ 14)** theo `team-answers.md`; bổ sung rằng ngày đã qua không đặt được và lời báo khi vượt phải **ghi rõ ngày xa nhất còn đặt được**. |
| 2 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` | đổi điều đã chốt; tự thêm; bỏ ngỏ | Xóa khỏi mục Làm và đưa `"làm màn quản trị để đổi số ngày"` sang mục **Không làm** theo đúng `team-answers.md` (`Không làm màn quản trị`). |
| 3 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` | bỏ ngỏ; thiếu | Bỏ cụm chung chung `"báo lỗi phù hợp"` và `"web từ chối"`: chốt rõ **máy chủ và giao diện đều từ chối** (`400`); vượt quá 14 ngày thì lời báo **ghi rõ ngày xa nhất còn đặt được**; ngày đã qua thì báo lỗi rõ ràng không cho đặt ngày trong quá khứ. |
| 4 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | bỏ ngỏ; đổi điều đã chốt | Chốt dứt khoát theo `team-answers.md`: mọi lịch đã đặt từ trước (còn hiệu lực) **đều được giữ nguyên**, kể cả khi xa hơn 14 ngày. |
| 5 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | bỏ ngỏ; đổi điều đã chốt | Chốt dứt khoát theo `team-answers.md`: **tính cả** ngày thứ 14 kể từ hôm nay (ngày thứ 14 vẫn đặt được; từ ngày thứ 15 trở đi bị từ chối), đồng thời ngày hôm nay đặt được. |
| 6 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | tự thêm (chưa có câu trả lời) | Tự chốt: đổi giờ (`reschedule`) không áp dụng trần 14 ngày tương lai (để giữ đúng cam kết giữ nguyên lịch cũ >14 ngày), nhưng **từ chối đổi giờ đối với lịch của ngày đã qua** (`date < hôm nay`) để không sửa dữ liệu quá khứ; kiểm tra tại máy chủ. |
| 7 | `Giới hạn được kiểm ở màn Đặt phòng.` | đổi điều đã chốt; thiếu | Bổ sung yêu cầu bắt buộc từ `team-answers.md`: **máy chủ phải kiểm tra và từ chối** (`POST /api/bookings` trả `400`), không chỉ chặn trên màn Đặt phòng. |
| 8 | `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` | bỏ ngỏ; thiếu | Thay `"xử lý hợp lý"` bằng tiêu chí nghiệm thu cụ thể cho: ngày hôm nay và ngày thứ 14 đặt được; ngày thứ 15 trở đi bị máy chủ từ chối (`400`) kèm lời báo ghi rõ ngày xa nhất còn đặt được; ngày đã qua bị từ chối; lịch đặt trước >14 ngày vẫn giữ nguyên. |
| 9 | *(Chưa nêu mốc giờ tính `"hôm nay"` và định dạng ngày hiển thị trong lời báo)* | thiếu (chưa có câu trả lời) | Tự chốt: tính `"hôm nay"` theo ngày địa phương của máy chủ (`YYYY-MM-DD`) để so sánh nhất quán với `date` trong DB; lời báo ghi ngày xa nhất theo định dạng tiếng Việt rõ ràng (`DD/MM/YYYY`), tránh lệch ngày quanh nửa đêm theo UTC. |

## 2. Đối chiếu kết quả agent duyệt ở hội thoại mới

Subagent rà soát độc lập (`bc83f874`, chỉ đọc `team-answers.md` và `booking-window.md`) đã trả về 11 nhận xét theo từng dòng. Đối chiếu với bảng tự rà soát ở mục 1:

### Chỗ agent tìm thêm được
- **Dòng 8 (`- Không làm: hạn mức theo người; duyệt ngoại lệ.`):** Agent chỉ ra mục `Không làm` trong spec đang **thiếu** điều đã chốt `"Không làm màn quản trị"` (`team-answers.md` dòng 8), đồng thời phát hiện spec tự thêm hai ý ngoài `team-answers.md` (`hạn mức theo người`, `duyệt ngoại lệ`).
- **Dòng 12 (bổ sung `"Hôm nay đặt được"`):** Agent phát hiện spec chưa khẳng định tường minh trường hợp biên `"Hôm nay đặt được"` (`team-answers.md` dòng 4), mới chỉ nói ngày quá xa và ngày đã qua.
- **Dòng 21 (`1. Đặt một ngày trong khoảng cho phép thì thành công.`):** Agent tách riêng dòng 21 là **thiếu**, vì viết chung chung và chưa đòi hỏi kiểm cả hai mốc biên (`hôm nay` và `ngày thứ 14`).

### Chỗ agent bỏ sót hoặc báo nhầm
- **Bỏ sót:**
  - Chưa chỉ ra chỗ thiếu về **mốc giờ tính `"hôm nay"`** (theo giờ địa phương máy chủ `YYYY-MM-DD` hay UTC — nếu dùng UTC sẽ lệch 1 ngày vào 00:00–07:00 giờ Việt Nam) và **định dạng ngày** in trong lời báo lỗi.
  - Ở dòng 17 (`Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi`), agent chỉ gắn nhãn `tự thêm` chứ chưa chỉ ra rủi ro nếu đổi giờ một lịch thuộc **ngày đã qua** (`date < hôm nay`), cũng như chưa chốt hướng xử lý.
- **Báo nhầm / quá tay:**
  - **Dòng 4 (`Có người giữ chỗ trước cả quý rồi không dùng.`):** Agent gắn nhãn `Tự thêm / Tự suy đoán` vì không có trong `team-answers.md`, nhưng đây là câu mô tả bối cảnh/vấn đề trong mục `## Vấn đề` (không làm sai quy tắc nghiệp vụ hay hành vi hệ thống).
  - **Dòng 8 (`- Không làm: hạn mức theo người; duyệt ngoại lệ.`):** Việc liệt kê rõ các thứ *không làm* giúp chặn agent tự mở rộng phạm vi ngoài ý muốn; điểm cần sửa ở đây chỉ là **bổ sung thêm `"Không làm màn quản trị"`** vào danh sách chứ không cần xóa bỏ giới hạn phạm vi an toàn này.

## 3. Tự chốt các chỗ chưa có câu trả lời và lý do

1. **Đổi giờ một lịch đã có (`PATCH /api/bookings/:id/reschedule`):**
   - **Chốt:** Cho phép đổi giờ đối với lịch còn hiệu lực có `date >= hôm nay` kể cả khi `date > hôm nay + 14 ngày`; **từ chối** (`400`) nếu đổi giờ cho lịch của ngày đã qua (`date < hôm nay`). Kiểm tra tại máy chủ.
   - **Lý do:** Giữ nhất quán với quyết định `"Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày"` (không khóa quyền đổi giờ hợp lệ của lịch cũ), đồng thời chặn sửa lịch trong quá khứ để khớp nguyên tắc `"Ngày đã qua thì không"`.
2. **Mốc giờ tính `"hôm nay"` và định dạng ngày trong lời báo lỗi:**
   - **Chốt:** Tính `"hôm nay"` theo ngày địa phương của máy chủ (`YYYY-MM-DD`, khớp định dạng lưu DB); lời báo lỗi khi vượt 14 ngày hiển thị ngày xa nhất theo định dạng `DD/MM/YYYY` (ví dụ: `"Chỉ được đặt trước tối đa 14 ngày (đến hết ngày DD/MM/YYYY)"`).
   - **Lý do:** Tránh lỗi lệch ngày quanh nửa đêm UTC khi dùng `toISOString()`, và giúp người dùng đọc rõ ngay ngày xa nhất còn đặt được.
3. **Phạm vi `"Không làm"` ngoài màn quản trị:**
   - **Chốt:** Giữ `hạn mức theo người; duyệt ngoại lệ` trong mục `Không làm` và bổ sung `màn quản trị để đổi số ngày`.
   - **Lý do:** Giúp khóa chặt phạm vi, tránh agent tự suy đoán thêm các tính năng liên quan khi cài đặt.
