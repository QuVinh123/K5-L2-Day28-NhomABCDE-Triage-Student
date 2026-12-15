# Báo cáo cá nhân Day 28 — Nguyễn Công Quý

- MSSV 2A202603149
- Nhóm ABCDE · P2 – Trưởng phân loại · T4

## Việc đã thực hiện

Tôi phụ trách lấy mẫu, phân loại mục 09–16, phản biện mục 17–21 và kiểm tra hồ sơ phân loại của nhóm. Với mã `ABCDE`, lệnh `python -m evalkit --sample ABCDE` chọn 40 episode từ 1.009 episode của v2. Đối chiếu với hàm `sampleEps` trong `error_triage.html` cho kết quả trùng 40/40 mã theo đúng thứ tự, không có mã lặp.

| Phạm vi | Loại lỗi quan sát được | Giả thuyết ban đầu |
| --- | --- | --- |
| 09–16 | 6 đổi ID, 1 sai kích thước, 1 sai lớp | 5 MDL, 2 LBL, 1 SNS |
| 17–21 | 4 đổi ID, 1 sai kích thước | 4 MDL, 1 SNS |

Bản nháp cục bộ gồm `ket-qua/sample40.json` và `ket-qua/triage.json`. Kiểm tra tự động xác nhận 40/40 mục thuộc mẫu, có mã nguyên nhân hợp lệ và có số trong bằng chứng. Các giả thuyết trên còn cần đối chiếu với bản phân loại của từng thành viên.

## Kiểm chứng và điều đã học

Trong phần 09–16, 6/8 episode thuộc phía nhãn. Khi đối chiếu cùng track nhãn và cùng loại lỗi, 4/6 episode có ít nhất một frame cũng gặp lỗi ở v1. Với hai episode phía dự đoán, việc so trực tiếp số ID giữa hai phiên bản có thể ghép nhầm xe. Cần đối chiếu các ID nhãn mà mỗi phiên bản ghép được trước và sau lần đổi.

Ở mục 09–13, bản nháp P2 có 3 MDL, 1 LBL và 1 SNS. Báo cáo P1 ghi 2 MDL, 2 LBL và 1 SNS. Chênh lệch tổng hợp chưa cho biết cụ thể mục nào bất đồng. Khi hợp nhất, cần so từng mã trong kênh nội bộ, kiểm tra quỹ đạo và độ khớp của hộp với cụm điểm LiDAR trước khi chốt.

Mẫu ưu tiên lỗi cấu trúc nên tỉ lệ nguyên nhân trong 40 mục không đại diện cho toàn bộ 1.009 episode. Đếm số mục đủ bằng chứng chỉ giúp kiểm tra hồ sơ. Độ đúng của từng kết luận còn phụ thuộc vào phép đo dùng để loại trừ giả thuyết khác.
