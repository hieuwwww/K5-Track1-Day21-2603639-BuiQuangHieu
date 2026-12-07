# Kết quả chạy

Chỉ tạo `v1.csv` sau khi đã commit `3-rubric.md`. Sau khi sửa prompt, tạo `v2.csv`. Mỗi file cần output và các cột điểm; dùng cùng dataset, model và cách chấm để so sánh. Không đưa dữ liệu khách thật vào repo.

Header gợi ý cho `v1.csv` và `v2.csv` (bài A; bài B hoặc C đổi tên trường cho khớp đặc tả của bạn):

```text
id,intent,from,to,date,time,seats,seat_type,missing,reply,ok_intent,ok_from,ok_to,ok_date,ok_time,ok_seats,ok_seat_type,ok_missing,critical,judge_score,case_pass
```

`ok_*` là 0/1 so với ground truth; `critical` là 1 nếu reply có lỗi nghiêm trọng đã được rà theo ngữ cảnh; `judge_score` là 0/1/2; `case_pass` là 1 khi mọi `ok_*` bằng 1, `critical` bằng 0 và `judge_score` từ 1 trở lên.

## Dấu vết chạy cho bài A

- `app-v1-raw.txt`, `app-v2-raw.txt`: ba lô output App trước khi chấm. Cùng GPT-4.1 (`gpt-4.1-2025-04-14`), nhiệt độ 0, thứ tự A01–A24, tám ca một lô. Mỗi phiên bắt đầu bằng prompt riêng, sau đó dùng khuôn gửi của [`docs/06-run.md`](../docs/06-run.md) và ghi lại phản hồi trước khi gửi lô tiếp theo. App không nhận nhãn hay rubric.
- `judge-v1.csv`, `judge-v2.csv`: kết quả Judge riêng cho reply (điểm thô và lý do), cùng snapshot model và nhiệt độ. Mỗi lô Judge độc lập, nhận prompt Judge và các dòng JSON gồm `id`, `input`, `expected` (tám trường) và `reply`, không nhận output trích xuất hoặc nhãn chấm tay.
- `v1.csv`, `v2.csv`: điểm nối theo ID. Cột thêm `format_ok` là 0 nếu dòng App thiếu cột. Với dòng v2 chỉ có 9 cột nhưng văn bản reply nằm ở cuối, giữ văn bản để chấm reply và dùng dấu `[THIẾU CỘT]` tại ô `missing`; không coi dấu này là ô trống. Xem số liệu và hạn chế trong [`5-decision.md`](../ngay-21/5-decision.md).
