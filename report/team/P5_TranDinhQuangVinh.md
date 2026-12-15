# Báo cáo cá nhân · Day 28

- Họ và tên — Trần Đình Quang Vinh (@QuVinh123)
- Nhóm ABCDE · P5 – Điều phối
- MSSV lưu trong bản nộp nội bộ.

## Việc đã thực hiện

Tôi chốt mã `ABCDE` trong [TEAM.md](../../TEAM.md), chia 40 vị trí thành 5 phần không trùng nhau, mỗi người xử lý 8 mục và phản biện 5 mục của người khác. Tôi tạo 5 nhánh cá nhân và nhánh tích hợp `integration/day28-triage`, kiểm tra nhánh đích của PR #1 và rà soát các tệp đã có trên GitHub.

Tôi chạy `python check_setup.py`, `python -m pytest -q` và `python -m evalkit --sample ABCDE`. Cả 9 bài kiểm thử đạt. Mẫu có 40 ID duy nhất, khớp 40/40 vị trí với hàm lấy mẫu của giao diện. Tệp chi tiết được giữ riêng để P2 tổng hợp.

## Phân loại 33–40

Cả 8 mục đều có bằng chứng định lượng. Tôi đối chiếu cùng nhãn ở cùng thời điểm giữa hai phiên bản với ngưỡng BEV IoU 0,3. Các mã dưới đây là nhận định của P5 trước khi nhóm thống nhất.

| Giả thuyết | Số mục | Bằng chứng và phép kiểm tra |
| --- | ---: | --- |
| MDL – mô hình | 3/8 | Trong hai đợt bỏ sót lớp 5, v1 ghép được 7/7 hộp còn v2 ghép 0/7. Với đợt phát hiện dư còn lại, cần kiểm tra mật độ điểm nền trước khi loại trừ mất tín hiệu. |
| SNS – cảm biến | 3/8 | Cả hai bản đều bỏ sót 22/22 quan sát. Trong cung ±30° quanh hướng vật thể, 119/119 quan sát nhãn khác không có điểm, so với 29/403 ngoài cung. Đây là số lượt quan sát theo cửa sổ, có thể đếm lại một vật. |
| PRC – quy trình | 2/8 | Cả hai đợt phát hiện dư nằm gần khoảng đứt. Tỷ lệ nhãn không ghép được trung bình theo frame vượt 90% trong từng đợt. Cần thử dịch thời gian để kiểm tra giả thuyết lệch đồng bộ. |

## Đối chiếu toàn mẫu

Tôi lập bản độc lập để so với báo cáo P2. Khi đổi từ ghép cùng thời điểm sang ghép nhãn với dự đoán muộn hơn một frame, 5 mục nghi PRC khôi phục 21/23 lượt. Bản này cần đối chiếu với JSON gốc của P2. Tôi cũng kiểm lại 12 thao tác sửa hướng, số liệu trong [báo cáo nhóm](group_report.md) và 5 trang trình chiếu.

## Phản biện 01–05 và điều đã học

Tôi phân tích độc lập 3 mục đổi ID và 2 mục sai kích thước. Với đổi ID, tôi kiểm tra thời gian hai ID cùng tồn tại và số frame mất ghép trước khi đổi. Nếu hai ID cùng xuất hiện, gộp nhãn có thể làm mất một vật thể thật.

Ở hai mục sai kích thước, cả hai phiên bản cùng ghép được 13/13 hộp. Chiều dài trung vị của nhãn là 12,07 m, của v1 là 11,795 m và của v2 là 7,31 m. Kết quả nghiêng về lỗi ước lượng chiều dài của v2. Cần kiểm thêm độ phủ điểm LiDAR dọc trục hộp. Báo cáo P1 và P2 lệch một lượt phân loại giữa MDL và SNS trên 8 mục đầu. Số tổng hợp chưa cho biết mục nào khác nhau.

Tôi học được rằng một hộp trống có thể do mất tín hiệu theo vùng. So sánh các vật cùng hướng và đối chiếu hai phiên bản giúp phân biệt hiện tượng này với lỗi riêng của v2.

AI hỗ trợ viết mã tính thống kê và đề xuất giả thuyết. Tôi đối chiếu thứ tự mẫu bằng hai cách, kiểm tra số mục có bằng chứng và chạy lại phép so sánh v1 với v2 trên máy.
