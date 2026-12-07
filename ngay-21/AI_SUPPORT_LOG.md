# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Người học làm gì? | Bằng chứng kiểm lại |
|---|---|---|---|
| Đối chiếu yêu cầu | Đọc repo, rubric và mục nộp bài LMS; đề xuất dùng đường dẫn repo mẫu. | Mở phiên Firefox riêng và xác nhận bài A, cấu trúc repo mẫu. | `SUBMISSION.md`, mục Lab chặng 6 trên LMS. Không thao tác nộp bài. |
| Task và ground truth | Viết đặc tả, soạn 24 ca, đối chiếu ngày/giờ và ghi các cách gán đã loại. | Chưa ghi nhận tự giải/soát chéo. | `kiem_dataset.py` kiểm số ca/nhóm; xem `2-dataset-review.md` cho căn cứ nhãn và phần soát chéo đang chờ. |
| Vibe check, rubric, quality bar | Chạy thử năm ca rồi chốt tiêu chí và ngưỡng theo rubric khóa. | Giao AI hỗ trợ làm trực tiếp; chưa ghi nhận người học tự duyệt từng ngưỡng. | Commit `80bb648` trước v1; không đổi ngưỡng sau khi thấy điểm. |
| Chat App | Gọi GPT-4.1 qua gateway cục bộ, tách ngữ cảnh v1/v2; gửi từng lô chỉ có prompt và tin nhắn giả lập kèm ID. | Không đưa dữ liệu khách thật. | Đọc output và kiểm đủ ID, model trả về; không gửi ground truth cho App. Kiểm mẫu nào cũng không đồng nghĩa đã chứng minh hiệu năng ở 10.000 khách. |
| Chấm điểm | Exact match theo ID, rà nội dung reply cho critical; GPT-4.1 Judge chạy riêng, có nhãn/tiêu chí nhưng không thấy cuộc chat App. | Chưa gửi nhãn chấm tay 8 ca. | Kiểm năm dòng v1; mẫu chấm tay không kèm điểm Judge. Giữ điểm Judge tạm tính, không báo đồng thuận người–máy khi chưa có nhãn. |
| Phân tích và quyết định | So số theo nhóm, tìm ca lỗi, áp luật đã chốt và thêm ca khó sau so sánh. | Cần xem lại kết luận trước khi tự nộp. | Đọc `4-analysis.md` và `5-decision.md`, phân biệt bằng chứng với giả thuyết; không push. |
