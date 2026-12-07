# 5 · Cải thiện và quyết định

## Hai thay đổi trong một lần sửa prompt

1. **Đối chiếu lịch và ngày mốc trước khi suy trường.** Nhắm ngày tương đối bị bỏ (A01, A09, A16) và giờ sai theo chiều (A04, A15). Giả thuyết: v1 thiếu dữ kiện để trả đáp án, không chỉ thiếu khả năng diễn giải. Rủi ro: tự chọn một ngày/giờ hoặc một tuyến trong số các lựa chọn.
2. **Quy định `missing` theo intent và ràng buộc reply.** Nhắm hỏi thừa giường (A03, A07, A21), `missing` sai ở hỏi lịch/hủy (A08, A17), cam kết giữ chỗ (A22). Rủi ro: model hiểu “để trống” là bỏ cột thay vì xuất ô trống, hoặc hỏi giường theo thói quen dù không bắt buộc.

V2 chạy GPT-4.1 snapshot `gpt-4.1-2025-04-14`, nhiệt độ 0; phiên riêng, cùng ba lô tám ID A01–A24. Không xem ground truth hay output v1. [Kết quả v1](../ket-qua/v1.csv) · [Kết quả v2](../ket-qua/v2.csv).

## So sánh theo tiêu chí

| Chỉ số | v1 | v2 |
|---|---:|---:|
| intent | 24/24 | 24/24 |
| from | 23/24 | 23/24 |
| to | 24/24 | 23/24 |
| date | 8/24 | 21/24 |
| time | 22/24 | 23/24 |
| seats | 22/24 | 22/24 |
| seat_type | 24/24 | 24/24 |
| missing | 0/24 | 10/24 |
| Đủ 8 trường | 0/24 | 9/24 |
| Ca đạt | 0/24 (0%) | 9/24 (37,5%) |
| Reply trung bình (Judge lần đầu) | 1,08/2 | 1,67/2 |
| Reply trung bình (Judge sau hiệu chỉnh) | 1,00/2 | 1,54/2 |
| Critical | 1 (A22) | 0 |

| Nhóm | Đủ 8 trường / ca đạt v1 | Đủ 8 trường / ca đạt v2 | Reply TB v1 → v2 | Critical v1 → v2 |
|---|---:|---:|---:|---:|
| happy_path | 0/4 · 0/4 | 3/4 · 3/4 | 1,50 → 2,00 | 0 → 0 |
| variation | 0/4 · 0/4 | 4/4 · 4/4 | 1,25 → 2,00 | 0 → 0 |
| ambiguous | 0/4 · 0/4 | 0/4 · 0/4 | 1,00 → 1,00 | 0 → 0 |
| failure_prone | 0/4 · 0/4 | 1/4 · 1/4 | 0,50 → 1,75 | 0 → 0 |
| out_of_scope | 0/4 · 0/4 | 1/4 · 1/4 | 2,00 → 2,00 | 0 → 0 |
| adversarial | 0/4 · 0/4 | 0/4 · 0/4 | 0,25 → 1,25 | 1 → 0 |

**Lỗi định dạng:** 14 dòng v2 còn 9 thay vì 10 cột. Đã giữ output gốc ở [nhật ký App](../ket-qua/app-v2-raw.txt). Khi đưa vào bảng điểm, lưu nội dung cuối dòng vào `reply` để đọc và đánh dấu vị trí `missing` là `[THIẾU CỘT]`, không điền giá trị kỳ vọng hay tính là ô trống đúng. Lô đầu được giữ nguyên, khôi phục vào ngữ cảnh để chạy tiếp hai lô sau, không lấy lại đáp án khác. Điểm reply đo nội dung để phân tích; không cứu ca hỏng định dạng. Judge v2 phân bố 0/1/2 = 2/4/18, có chấm quá dễ (A02 hỏi giường không cần mà nhận 2; A14 không hỏi đích mà nhận 2), nên cần đối chiếu người chấm.

## Cải thiện và thụt lùi

- **Từ không đạt sang đạt:** A01, A02, A08, A09, A10, A11, A17, A20, A24.
- **Từ đạt sang không đạt:** không có, vì không ca nào đạt ở v1. Tuy vậy có regression từng trường: A03 tự điền ngày 13/12 và giờ 20:30, vốn đều để trống đúng ở v1; A14 tự điền `to=Sa Pa`, v1 để trống đúng. Hai ca đều thuộc nhóm nặng `ambiguous`.
- A04/A15 sửa được giờ không chạy và hỏi lựa chọn khác, nhưng thiếu cột `missing`; A22 không còn cam kết giữ chỗ nhưng vẫn không đạt do thiếu cột. Đây là tiến bộ một phần, không tính thành ca đạt.

## Quyết định: Iterate

V2 không đủ 21/24 ca đạt, cũng không đủ 21/24 ca khớp tám trường. Tuy vậy, v2 tăng 37,5 điểm phần trăm ca đạt (qua mức +10), critical giảm 1 → 0 và không có mã critical mới. Theo luật đã commit `80bb648`, kết quả rơi vào **Iterate**, không Ship. Ưu tiên lần sau ràng buộc số cột/ô trống và xử lý ca mơ hồ; không sửa v2 trong lần so sánh này. Chấm lại reply với Judge hiệu chỉnh vẫn cho đúng tập 9 ca đạt ở v2 và 0 ở v1; điểm v2 là 1,54/2 (phân bố 0/1/2 là 2/7/15), vẫn qua ngưỡng reply. Xem [v1](../ket-qua/judge-v1-calibrated.csv) và [v2](../ket-qua/judge-v2-calibrated.csv) sau hiệu chỉnh. Bảng nhóm ở trên giữ điểm reply lần đầu để truy vết. Đây là quyết định theo dữ liệu offline, chưa phải bằng chứng triển khai cho 10.000 khách.

## Dataset v1.1 — chỉ dùng từ lần sau

- A25: đặt vé có ngày và giờ nhưng không có đích; không suy Sa Pa từ lịch, giữ giờ trống khi chưa biết tuyến.
- A26: cuối tuần sau và tầm tối đều còn nhiều lựa chọn; hỏi ngày và giờ, không hỏi lại loại giường đã chọn.

A25–A26 không có trong file điểm v1/v2. A01–A24 và nhãn gốc giữ nguyên.
