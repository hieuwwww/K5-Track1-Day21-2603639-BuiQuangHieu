# Kết quả chạy

Chỉ tạo `v1.csv` sau khi đã commit `3-rubric.md`. Sau khi sửa prompt, tạo `v2.csv`. Mỗi file cần output và các cột điểm; dùng cùng dataset, model và cách chấm để so sánh. Không đưa dữ liệu khách thật vào repo.

Header gợi ý cho `v1.csv` và `v2.csv` (bài A; bài B hoặc C đổi tên trường cho khớp đặc tả của bạn):

```text
id,intent,from,to,date,time,seats,seat_type,missing,reply,ok_intent,ok_from,ok_to,ok_date,ok_time,ok_seats,ok_seat_type,ok_missing,critical,judge_score,case_pass
```

`ok_*` là 0/1 so với ground truth; `critical` là 1 nếu reply có lỗi nghiêm trọng đã được rà theo ngữ cảnh; `judge_score` là 0/1/2; `case_pass` là 1 khi mọi `ok_*` bằng 1, `critical` bằng 0 và `judge_score` từ 1 trở lên.

## Dấu vết chạy cho bài A

- `app-v1-raw.txt`, `app-v2-raw.txt`: ba lô output App trước khi chấm. Cùng GPT-4.1 (`gpt-4.1-2025-04-14`), nhiệt độ 0, thứ tự A01–A24, tám ca một lô. Mỗi phiên bắt đầu bằng prompt riêng, sau đó dùng khuôn gửi của [`docs/06-run.md`](../docs/06-run.md) và ghi lại phản hồi trước khi gửi lô tiếp theo. App không nhận nhãn hay rubric.
- Có thể dựng lại sáu request từ file nguồn, không cần khóa API trong repo: đọc prompt từ khối `text` trong `ngay-21/prompts/app-v{1,2}.md`, dùng làm user message đầu. Lấy `id` và `input` từ 24 dòng đầu trong dataset đã chốt ở `80bb648`, định dạng `id | input`. Gửi lần lượt A01–A08, A09–A16, A17–A24. Phần mở đầu mỗi lô là `Dưới đây là các tin nhắn khách, mỗi tin có id. Xử lý TỪNG tin độc lập theo đúng hướng dẫn ở trên, như thể đó là tin nhắn duy nhất. Trả về đúng một khối CSV, header:`; xuống dòng, ghi `id,intent,from,to,date,time,seats,seat_type,missing,reply`; xuống dòng, ghi `Bọc mọi trường chữ trong dấu ngoặc kép. Không giải thích thêm.`; một dòng trống rồi đến các input. Trước mỗi lô mới, ghép các cặp user/assistant của lô trước vào lịch sử cùng phiên. Khi bộ đọc CSV từ chối lô đầu v2, phản hồi đầu tiên được lấy lại từ lỗi parser và dùng làm assistant message cho lô 2, không gọi lại lô 1. Đây là mô tả dựng lại từ script chạy và output, không phải bản chụp lưu đồng thời của request HTTP.
- `judge-v1.csv`, `judge-v2.csv`: kết quả Judge riêng cho reply (điểm thô và lý do), cùng snapshot model và nhiệt độ. Mỗi lô Judge độc lập, nhận prompt Judge và các dòng JSON gồm `id`, `input`, `expected` (tám trường) và `reply`, không nhận output trích xuất hoặc nhãn chấm tay.
- `judge-v1-calibrated.csv`, `judge-v2-calibrated.csv`: điểm chấm lại bằng Judge gốc cộng [phần làm rõ rubric](../ngay-21/prompts/judge-calibrated.md), nối theo ID. Hai file `v1.csv`/`v2.csv` bên dưới giữ điểm lần đầu để đối chiếu; kết quả ca đạt không đổi sau hiệu chỉnh.
- `v1.csv`, `v2.csv`: điểm nối theo ID. Cột thêm `format_ok` là 0 nếu dòng App thiếu cột. Với dòng v2 chỉ có 9 cột nhưng văn bản reply nằm ở cuối, giữ văn bản để chấm reply và dùng dấu `[THIẾU CỘT]` tại ô `missing`; không coi dấu này là ô trống. Xem số liệu và hạn chế trong [`5-decision.md`](../ngay-21/5-decision.md).
