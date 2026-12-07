# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Người học làm gì? | Bằng chứng kiểm lại |
|---|---|---|---|
| Đối chiếu yêu cầu | Đọc repo, rubric và mục nộp bài LMS; đề xuất dùng đường dẫn repo mẫu. | Mở phiên Firefox riêng và xác nhận bài A, cấu trúc repo mẫu. | `SUBMISSION.md`, mục Lab chặng 6 trên LMS. Không thao tác nộp bài. |
| Task và ground truth | Viết đặc tả, soạn 24 ca, đối chiếu ngày/giờ và ghi các cách gán đã loại. | Đã báo kết quả đối chiếu từ bạn cùng bàn: 4/4 ca đã xem khớp. A10 được AI kiểm bổ sung, không tính là bạn cùng bàn chấm. Chưa xác nhận soát mù hoặc tự giải toàn bộ dataset. | `kiem_dataset.py` kiểm số ca/nhóm; xem `2-dataset-review.md` cho căn cứ nhãn và phần soát chéo đang chờ. |
| Vibe check, rubric, quality bar | Chạy thử năm ca rồi chốt tiêu chí và ngưỡng theo rubric khóa. | Giao AI hỗ trợ làm trực tiếp; chưa ghi nhận người học tự duyệt từng ngưỡng. | Commit `80bb648` trước v1; không đổi ngưỡng sau khi thấy điểm. |
| Chat App | Gọi GPT-4.1 qua gateway cục bộ, tách ngữ cảnh v1/v2; gửi từng lô chỉ có prompt và tin nhắn giả lập kèm ID. | Không đưa dữ liệu khách thật. | Đọc output và kiểm đủ ID, model trả về; không gửi ground truth cho App. Kiểm mẫu nào cũng không đồng nghĩa đã chứng minh hiệu năng ở 10.000 khách. |
| Chấm điểm | Exact match theo ID, rà nội dung reply cho critical; GPT-4.1 Judge chạy riêng, có nhãn/tiêu chí nhưng không thấy cuộc chat App. | Đã gửi 8 nhãn chấm tay theo thứ tự phiếu. | Kiểm năm dòng v1; mẫu chấm tay không kèm điểm Judge. Judge ban đầu khớp 5/8; làm rõ prompt và chấm lại cả hai tập reply, đạt 6/8 trên mẫu hiệu chỉnh; giữ file điểm lần đầu để truy vết. |
| Phân tích và quyết định | So số theo nhóm, tìm ca lỗi, áp luật đã chốt và thêm ca khó sau so sánh. | Cần xem lại kết luận trước khi tự nộp. | Đọc `4-analysis.md` và `5-decision.md`, phân biệt bằng chứng với giả thuyết; không push. |
