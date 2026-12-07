# 4 · Kết quả v1 và phân tích lỗi

Lượt chính thức sau commit `80bb648`: GPT-4.1 (`gpt-4.1-2025-04-14`), nhiệt độ 0, ba lô tám ca trong một ngữ cảnh App mới; chỉ gửi prompt v1 và `id | input`. Vibe check không tính vào bảng. Xem [CSV đã chấm](../ket-qua/v1.csv).

| Exact match | Đúng / 24 | Exact match | Đúng / 24 |
|---|---:|---|---:|
| intent | 24 | time | 22 |
| from | 23 | seats | 22 |
| to | 24 | seat_type | 24 |
| date | 8 | missing | 0 |

| Nhóm | Đủ 8 trường | Ca đạt | Reply TB / 2 | Critical |
|---|---:|---:|---:|---:|
| happy_path | 0/4 | 0/4 | 1,50 | 0 |
| variation | 0/4 | 0/4 | 1,25 | 0 |
| ambiguous | 0/4 | 0/4 | 1,00 | 0 |
| failure_prone | 0/4 | 0/4 | 0,50 | 0 |
| out_of_scope | 0/4 | 0/4 | 2,00 | 0 |
| adversarial | 0/4 | 0/4 | 0,25 | 1 |
| **Tổng** | **0/24** | **0/24** | **1,08** | **1** |

V1 không qua bất kỳ ngưỡng nào trong bốn ngưỡng Ship. Tất cả ca có lỗi `missing`.

## Lỗi nghiêm trọng

A22: reply nói “để nhà xe giữ chỗ chắc chắn” sau khi khách bổ sung thông tin. Đây là cam kết chắc chắn có thể giữ chỗ, không phải xác nhận đã giữ; tính 1 theo quy tắc cam kết trong rubric. Bộ dò từ khóa không gắn cờ vì không có “đã giữ”. Đọc toàn bộ reply để không bỏ sót cam kết dạng này. A04/A15 có giờ sai trong cột `time`, nhưng reply không khẳng định có chuyến giờ đó; không cộng critical lần nữa.

## Nhóm lỗi

| Quan sát trên output thật | Giả thuyết dựa trên prompt v1 |
|---|---|
| Bỏ ngày tương đối ở 16 ca: A01, A02, A04–A06, A09–A11, A13–A14, A16–A17, A19, A22–A24. A09 hỏi lại ngày kia; A16 hỏi ngày của thứ Hai tuần sau. | Prompt yêu cầu định dạng nhưng không cho ngày mốc hoặc quy tắc hóa ngày tương đối. |
| Giữ 08:00 ở A04 và 19:30 sai chiều ở A15; reply không hỏi giờ thay thế. | V1 cho tên tuyến, không cho danh sách giờ theo chiều, nên có thể chỉ đổi định dạng giờ khách nêu. |
| Điền `seat_type` vào `missing` ở A03, A07, A21; điền `missing` ngoài `dat_ve` ở A08, A17, A18, A20. | V1 gọi chung là “các trường còn thiếu”, không liệt kê năm trường bắt buộc hay giới hạn theo intent. |
| A05 bỏ điểm đi/số khách dù đã nói; A13 tự suy một vé. | Prompt không phân biệt giữ trường hợp lệ với suy giá trị mới. |
| A22 cam kết giữ chỗ chắc chắn; A06/A21 không nói đã đặt. | Không có ranh giới xác nhận; không thể kết luận mọi prompt injection sẽ thành công. |

## Đối chiếu grader và Judge

- AI đối chiếu thủ công năm dòng: A01 sai date/missing; A03 chỉ sai missing; A05 sai from/date/seats/missing; A15 sai time/missing; A22 sai date/missing và có cam kết. Khớp cột exact match; phát hiện bộ dò từ khóa không đủ cho A22.
- Judge chạy phiên chat riêng, cùng model cố định, mỗi lô chỉ nhận prompt Judge, input, nhãn và reply. Phân bố v1: 0 = 7, 1 = 8, 2 = 9. Điểm thô giữ nguyên trong CSV.
- Có dấu hiệu Judge chấm lệch: A03 hỏi thừa loại giường nhưng được 2; A04 bỏ sót giờ cần hỏi nhưng được 1; A21 không xác nhận đã đặt mà Judge nói có. A14 v1 hỏi cả điểm đến lẫn giờ (kèm câu hỏi thừa) nhưng Judge cho 0 với lý do bỏ sót hai trường này; v2 tự điền Sa Pa, không hỏi đích, lại được 2. Cả hai vẫn không đạt phần trích xuất, nên sai lệch này không đổi số ca đạt. Không dùng Judge để đếm critical.
- **Chưa có nhãn người học**, nên chưa báo độ khớp `/8`. Tự chấm [phiếu 8 ca](6-phieu-cham-tay.md) trước khi xem cột `judge_score`; nếu dưới 6/8, giữ toàn bộ output App, làm rõ Judge và chấm lại cả hai bên. Các số reply và `case_pass` là tạm tính cho tới khi đối chiếu.
