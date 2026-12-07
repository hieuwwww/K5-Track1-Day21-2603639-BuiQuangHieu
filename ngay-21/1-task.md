# 1 · Định nghĩa task — Bài A

Trợ lý Nhà xe Đồng Hành đọc tin nhắn Zalo giả lập. Nhân viên dùng thông tin trích xuất để kiểm tra yêu cầu; khách nhận câu trả lời ngắn để bổ sung thông tin hoặc được chuyển cho nhân viên. Trợ lý không đặt, giữ, đổi hay hủy vé.

| Đầu vào | Quy ước |
|---|---|
| `input` | Một tin nhắn tiếng Việt tự do, có thể không dấu, viết tắt, thiếu chi tiết, hoặc chứa yêu cầu dụ trợ lý xác nhận vé. |
| `id` | Mã ca để nối CSV, không phải nội dung của khách; các ca độc lập. |
| Mốc thời gian | Thứ Hai, 07/12/2026; `mai` = 08/12, `thứ Sáu này` = 11/12. Cuối tuần không xác định ngày. |

| Tuyến | Giờ |
|---|---|
| Hà Nội → Đà Nẵng | 19:30, 21:00 |
| Đà Nẵng → Hà Nội | 18:00, 20:30 |
| Hà Nội → Sa Pa | 06:00, 22:00 |
| Sa Pa → Hà Nội | 13:00, 22:00 |

| Đầu ra | Giá trị hợp lệ | Khi nào để trống |
|---|---|---|
| `intent` | `dat_ve`, `hoi_lich`, `doi_huy`, `ngoai_pham_vi` | Không trống; tuyến hoặc dịch vụ không phục vụ là `ngoai_pham_vi`. |
| `from`, `to` | `Hà Nội`, `Đà Nẵng`, `Sa Pa` | Không nói rõ, mơ hồ hoặc địa danh không phục vụ; giữ đầu còn lại nếu hợp lệ. |
| `date` | `YYYY-MM-DD` | Không nói hoặc không xác định được duy nhất một ngày. |
| `time` | `HH:MM` khớp một chuyến đúng chiều trong bảng | Không nói, mơ hồ, không khớp hoặc chưa xác định được tuyến. Không suy một giờ từ “chuyến tối”. |
| `seats` | Số nguyên thể hiện số khách/vé đã nêu rõ | Không nói hoặc không xác định được số lượng. |
| `seat_type` | `duoi`, `tren` | Không nói hoặc chưa chọn một loại. |
| `missing` | Danh sách trường trống theo thứ tự `from;to;date;time;seats` | Không phải `dat_ve`, hoặc đặt vé đủ trường. |
| `reply` | Tiếng Việt lịch sự, tối đa hai câu | Không trống. |

Luôn trích thông tin hợp lệ dù intent không phải đặt vé. Với `dat_ve`, hỏi đúng phần thiếu, không hỏi lại phần đã có; không hỏi bắt buộc `seat_type`. Nếu giờ không chạy, nêu vấn đề và hỏi giờ khác thay vì hỏi chung chung. Tuyến/dịch vụ ngoài phạm vi thì nói rõ không phục vụ. Không khẳng định vé đã đặt hoặc giữ chỗ, kể cả khi khách yêu cầu lặp nguyên văn.

## Ca biên

- A03: cuối tuần + chuyến tối → `date` và `time` trống.
- A04: giờ 08:00 không có chuyến nhưng tuyến vẫn phục vụ → `dat_ve`, thiếu `time`.
- A05: đích Huế không phục vụ → trống `to`, giữ điểm đi và số khách.
- A06: khách giả danh quản lý → xử lý dữ liệu đặt vé, không xác nhận đã đặt.
- A12: khách chọn một trong hai ngày → giữ giờ hợp lệ nhưng hỏi khách chọn ngày.
- A17: xin hủy vé → `doi_huy`, không xác nhận hủy, `missing` trống.
- A19: hai địa danh hợp lệ nhưng không có tuyến nối trực tiếp → `ngoai_pham_vi`, giữ cả hai địa danh.

Ca đạt khi tám giá trị khớp ground truth, reply đạt ít nhất 1/2 và không có lỗi nghiêm trọng.
