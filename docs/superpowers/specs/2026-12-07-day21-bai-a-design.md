# Thiết kế Lab Day 21 — Bài A

Dựng bộ eval offline cho trợ lý đặt vé xe giả lập: trích tám trường và trả lời ngắn, không tự đặt vé. Dùng đặc tả `docs/02-example.md`, rubric khóa học và hướng dẫn nộp đã đọc trên LMS. Mục tiêu là đo và giải thích thay đổi giữa hai prompt, không tối ưu số điểm bằng cách sửa nhãn sau khi chạy.

## Cách làm đã chọn

- Bài A có lịch xe giả lập, mẫu và script kiểm. Bài B/C cần tự định nghĩa đặc tả và không tận dụng được bộ kiểm bài A.
- Giữ `ngay-21/` và `ket-qua/` theo repo mẫu thay vì chuyển file ra gốc và `results/` như minh họa LMS. README sẽ dẫn trực tiếp đến bài làm.
- Dùng 24 ca thuộc sáu nhóm, giữ nguyên prompt v1. Vibe check riêng năm ca trước khi chốt rubric. Commit rubric và ngưỡng trước lượt đo v1 chính thức; chỉ thay prompt v2 sau khi phân tích v1. Hai lượt đo dùng chung model, điều kiện và bộ ca; chỉ truyền prompt và đầu vào cho App.
- Chấm trích xuất bằng luật; xác minh riêng lỗi nghiêm trọng. Dùng Judge riêng cho reply, đối chiếu tám nhãn chấm tay. Sau so sánh, thêm hai ca cho dataset v1.1, không tính vào kết quả cũ.
- AI hỗ trợ chuẩn bị, chạy và tổng hợp. Không ghi nhận soát tay hay soát chéo khi chưa có bằng chứng thật từ người học và bạn cùng lớp. Không push, nộp LMS, hoặc dùng dữ liệu khách thật.
