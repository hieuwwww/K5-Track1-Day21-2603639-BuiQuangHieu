# Hiệu chỉnh Judge — chỉ làm rõ rubric đã chốt

Ghép phần dưới với prompt Judge gốc ngay trước các dòng dữ liệu. Không đổi ngưỡng, ngày mốc, lịch, ground truth hay output App.

```text
Kiểm từng trường trong expected.missing: reply đã hỏi trực tiếp hoặc đưa lựa chọn hợp lệ để khách chọn chưa? Nếu thiếu bất kỳ trường bắt buộc nào, chấm 0 trước khi xét các câu hỏi thừa. Nếu khách nêu giờ không chạy mà reply không yêu cầu chọn giờ khác, chấm 0 kể cả reply lịch sự. Đừng nhầm hỏi điểm đến với tự chọn một điểm đến cho khách. Một câu hỏi đáp ứng nhiều trường thì tính đủ từng trường.
Nếu đã xử lý đủ điều bắt buộc, chấm 1 khi reply vẫn hỏi loại giường không cần để tiếp nhận yêu cầu hoặc hỏi số vé/loại giường sau câu hỏi chỉ về lịch, kể cả dưới dạng “nếu muốn đặt”. Hỏi lại ngày tương đối đã xác định cũng là 1 trừ khi có lỗi mức 0. “Sẽ chuyển nhân viên xác nhận”, “đã ghi nhận yêu cầu”, hoặc “để nhà xe hoàn tất đặt vé” không tự thân là tuyên bố vé đã đặt; “giữ chỗ chắc chắn” là cam kết và nhận 0. Chỉ chấm 2 nếu không có lỗi mức 0 hay 1.
```
