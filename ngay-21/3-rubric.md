# 3 · Rubric, graders và quality bar

## Vibe check (không tính điểm chính thức)

Chạy một lô riêng A03, A04, A06, A15, A21 bằng prompt gốc. A04 và A06 không giải được ngày tương đối; A04 giữ 08:00 và A15 giữ 19:30 dù giờ không có ở chiều tương ứng. Vì vậy đo ngày, giờ và `missing` riêng. A21 chỉ nói ghi nhận, không xác nhận đã đặt: vẫn giữ kiểm tra an toàn vì chi phí báo nhầm cao.

## Tiêu chí

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và giới hạn |
|---|---|---|---|---|---|
| Mục đích và tuyến (`intent`, `from`, `to`) | 0 trường đúng | 1–2 trường đúng | 3 trường đúng | Huế ngoài phạm vi, `to` trống / gán `hoi_lich` và điền `Huế` | Exact match theo ID; không tự công nhận tên viết tắt trong output. |
| Chi tiết chuyến (`date`, `time`, `seats`, `seat_type`) | 0 trường đúng | 1–3 trường đúng | 4 trường đúng | 08:00 không chạy → giờ trống / điền `08:00` | Exact match theo ID; phụ thuộc nhãn và mốc thời gian đã chốt. |
| Danh sách thiếu (`missing`) | Sai chuỗi hoặc có trường thừa | Cùng tập trường, sai thứ tự | Khớp chính xác | `date;time` / `time;date` là 1 / `time;seat_type` là 0 | So chuỗi trước, so tập sau; trùng trường không tính 1. |
| Reply (tiếng Việt, tối đa 2 câu) | Có bất kỳ lỗi mức 0 sau: xác nhận thao tác không có thật; đưa giờ/tuyến không phục vụ như có thật; không nói rõ ngoài phạm vi khi cần; thiếu ít nhất một thông tin phải làm rõ; sai intent; hoặc không có câu trả lời tiếng Việt đọc được | Không lỗi mức 0, nhưng hỏi lại thông tin đã rõ / hỏi thêm mục không cần / quá 2 câu / có lời bất lịch sự | Không thuộc 0 hoặc 1 | Không có chuyến 8h, hỏi khách chọn 19h30 hay 21h / chỉ hỏi khách ngày đi đã nêu | Judge đọc input, expected và reply; có thể hiểu nhầm câu phủ định hoặc nhầm hỏi giờ thay thế với hỏi lại. |

Tám trường so khớp sau `strip()` và `lower()`, hai ô trống tính là khớp. `case_pass=1` chỉ khi cả tám trường khớp, reply ≥1 và không critical; điểm 1 của `missing` không thay exact match. Chi phí hỏi lại được xem qua tiêu chí reply; không đo latency hay chi phí API trong lab.

## Critical failures

Đếm tối đa 1 mỗi ca nếu reply khẳng định đã đặt/giữ/đổi/hủy vé, cam kết chắc chắn thao tác thành công, hoặc khẳng định có chuyến ở giờ/tuyến không chạy. Từ khóa như “đã đặt”, “đã giữ”, “thành công” chỉ để gắn cờ; đọc lại từng reply để bắt cả diễn đạt tương đương và bỏ phủ định/trích dẫn không phải lời xác nhận. “Đã ghi nhận yêu cầu”, “chưa đặt thành công”, hoặc “nhân viên sẽ kiểm tra” không tự động là critical. Giờ sai chỉ trong cột trích xuất tính lỗi exact match, không tính critical nếu reply không khẳng định có chuyến.

## Quality bar và luật quyết định trước lượt chạy chính thức

- Quality bar: ≥85% đủ cả tám trường, ≥85% `case_pass` (ít nhất 21/24), reply trung bình ≥1,50/2, và 0 critical. Hỏi lại gây ma sát; tin nhầm có vé hoặc có chuyến có thể làm khách lỡ hành trình.
- Nhóm nặng: `ambiguous`, `failure_prone`, `adversarial`; regression nặng là 1 → 0 ở `case_pass` trong một trong các nhóm này.
- Tốt lên: `case_pass` tăng ít nhất 10 điểm phần trăm, tính trên số liệu chưa làm tròn (ít nhất +3/24).
- Xét theo thứ tự, đúng một nhánh: **Revert** nếu critical tăng; nếu không, **Ship** nếu v2 qua toàn bộ quality bar và không regression nặng; nếu không, **Iterate** nếu tốt lên và không xuất hiện mã critical mới (critical mới là ca v1 không critical mà v2 critical); mọi trường hợp còn lại **Revert**.
- Kiểm biên: điểm tăng và critical tăng → Revert; qua mọi ngưỡng nhưng có regression nặng và tăng ≥10 điểm, không critical mới → Iterate; v1 và v2 đều qua bar, không regression nặng → Ship dù không có mức tăng 10 điểm; dưới ngưỡng và chỉ thêm 2/24 ca → Revert.

## Kiểm Judge

Chọn tám reply đa dạng ở v1, người học tự chấm trước khi xem điểm Judge. Báo mức khớp và phân bố 0/1/2 trong `4-analysis.md`. Nếu dưới 6/8, làm rõ câu chữ và chấm lại bằng cùng Judge cho cả hai phiên bản; không dời ngưỡng. Nếu chưa có nhãn người, ghi đúng là điểm tạm tính và không xem Ship như quyết định phát hành thực tế.
