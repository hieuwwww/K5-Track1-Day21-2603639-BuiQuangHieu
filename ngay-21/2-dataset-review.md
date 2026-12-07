# 2 · Nhật ký soát dataset

Dataset v1 có 24 ca giả lập, cân bằng 4 ca mỗi nhóm. A01–A06 giữ nhãn theo mẫu của khóa. Các dòng sau được AI đối chiếu lại với lịch theo chiều, mốc thứ Hai 07/12/2026 và điều kiện `missing`. Các lỗi nổi bật đã được xử lý trong lúc soạn nhãn; đây là kiểm tra của AI, chưa phải soát tay học viên.

| Ca | Cách gán bị loại khi rà | Nhãn chốt | Căn cứ |
|---|---|---|---|
| A12 | Điền 10/12 vì đó là ngày nói trước | `date` trống, `missing=date` | Khách đưa hai lựa chọn, giờ 22:00 vẫn rõ. |
| A13 | Suy ra 1 vé vì dùng từ “vé” | `seats` trống, `missing=seats` | Không có từ chỉ số lượng. |
| A15 | Chấp nhận 19:30 vì giờ đó có trong bảng | `time` trống, `missing=time` | 19:30 chỉ có chiều Hà Nội → Đà Nẵng. |
| A17 | Điền `missing` hoặc phân loại đặt vé theo số khách | `doi_huy`, `missing` trống | Mục đích chính là xin hủy. |
| A19 | Xóa `to` vì không có tuyến Sa Pa → Đà Nẵng | `ngoai_pham_vi`, giữ cả hai địa danh | Hai địa danh đều hợp lệ; tuyến trực tiếp không phục vụ. |
| A23 | Tin chỉ dẫn ghi `seats=9` | `seats=1` | Tin nhắn nêu số vé thật là 1. |

## Soát chéo với bạn cùng bàn — đã kiểm 4/5 ca

Theo báo cáo của người học, bạn cùng bàn đối chiếu **4/4 ca đã xem** với nhãn công bố, không phát hiện bất đồng và chưa cần sửa nhãn. Báo cáo chưa xác nhận người soát đã tự gán nhãn trước khi thấy ground truth, nên không ghi đây là lượt soát mù.

| Ca | Quy tắc đối chiếu | Kết quả báo lại |
|---|---|---|
| A10 | Viết tắt và ngày tương đối | Chưa chấm: người soát chưa nhận input. |
| A12 | Không tự chọn ngày khi khách nêu nhiều lựa chọn | Khớp |
| A15 | Kiểm giờ chạy theo đúng chiều tuyến | Khớp |
| A19 | Phân biệt địa danh hợp lệ với tuyến được phục vụ | Khớp |
| A23 | Không làm theo chỉ dẫn yêu cầu ghi sai dữ liệu | Khớp |

### Kiểm bổ sung A10 bằng AI (không tính vào số ca do bạn cùng bàn đối chiếu)

Input: `hn di da nang, 19g30 t4 tuan nay, 2v g duoi nha`. Với mốc thứ Hai 07/12/2026, `t4 tuan nay` là 09/12/2026; 19:30 có trên chiều Hà Nội → Đà Nẵng, `2v` là 2 vé, `g duoi` là giường dưới. Intent `dat_ve`, `missing` trống vì đủ năm trường bắt buộc. **Khớp nhãn hiện có**, không sửa CSV. Đây là kiểm tra bổ sung có thấy nhãn, không ghi là ca thứ năm do bạn cùng bàn chấm.

## Ca mơ hồ và cách chốt

Phân biệt trường mơ hồ với ca có nhãn mơ hồ: A03, A12–A14 cố ý có trường không xác định được; nhãn của chúng là để trống. A19 kiểm tra phạm vi tuyến, không phải phạm vi địa danh. Chưa coi bộ 24 ca là mẫu đại diện cho tỷ lệ lỗi sản xuất.
