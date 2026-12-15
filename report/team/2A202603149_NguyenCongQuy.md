# Báo cáo cá nhân Day 28 — Nguyễn Công Quý

- MSSV 2A202603149
- Nhóm ABCDE · P2 – Trưởng phân loại · T4

## Việc đã thực hiện

Tôi phụ trách lấy mẫu, phân loại mục 09–16, phản biện mục 17–21 và kiểm tra hồ sơ phân loại của nhóm. Với mã `ABCDE`, lệnh `python -m evalkit --sample ABCDE` chọn 40 episode từ 1.009 episode của v2. Đối chiếu với hàm `sampleEps` trong `error_triage.html` cho kết quả trùng 40/40 mã theo đúng thứ tự, không có mã lặp.

| Phạm vi | Loại lỗi quan sát được | Phân loại P2 |
| --- | --- | --- |
| 09–16 | 6 đổi ID, 1 sai kích thước, 1 sai lớp | 4 MDL, 3 LBL, 1 SNS |
| 17–21 | 4 đổi ID, 1 sai kích thước | 4 MDL, 1 SNS |

Bản phân loại độc lập của P2 gồm 23 MDL, 9 SNS, 6 LBL và 2 PRC trên 40 episode. Hai tệp nội bộ `ket-qua/sample40.json` và `ket-qua/triage.json` khớp đủ 40 mã, không trùng, 40/40 bằng chứng có số. Sau khi nhập và xuất lại bằng các hàm của giao diện lớp, nội dung cả hai tệp đều giữ nguyên.

## Kiểm chứng và điều đã học

Trong phần 09–16, 6/8 episode thuộc phía nhãn. Khi đối chiếu cùng track nhãn và cùng loại lỗi, 4/6 episode có ít nhất một frame cũng gặp lỗi ở v1. Với hai episode phía dự đoán, việc so trực tiếp số ID giữa hai phiên bản có thể ghép nhầm xe. Cần đối chiếu các ID nhãn mà mỗi phiên bản ghép được trước và sau lần đổi.

Ở mục 09–13, một lần đổi ID đi kèm bước dịch tâm nhãn sau bù chuyển động vượt 2 m và lớn hơn 4 lần trung vị của track. Vì vậy tôi ưu tiên giả thuyết LBL cho trường hợp này. Ngưỡng trên chỉ dùng để phát hiện bước nhảy bất thường. Phân bố sau kiểm tra là 2 MDL, 2 LBL và 1 SNS, khớp tổng hợp phản biện của P1. Số lượng trùng nhau chưa chứng minh hai bên chọn cùng mã cho từng mục.

Trong 5 mục phản biện 17–21, có 3 lần đổi ID phía nhãn và 1 lần phía dự đoán. Các ID nhãn trong trường hợp phía dự đoán có lúc cùng xuất hiện. Vì vậy không đủ cơ sở gộp hai track chỉ vì chúng từng khớp cùng một ID dự đoán. Mục còn lại là sai kích thước. Khi so hai phiên bản, cần giới hạn ở các frame cả hai cùng khớp nhãn.

Phần 01–08 còn khác báo cáo P1. P2 ghi 7 MDL và 1 LBL, P1 ghi 6 MDL, 1 LBL và 1 SNS. Cả 8 mục đều có tối thiểu 5 điểm LiDAR trong hộp theo thống kê của công cụ. Vẫn cần so mật độ điểm với các frame lân cận trước khi loại trừ suy giảm tín hiệu. Chưa có bản trả lời riêng của các thành viên để xác nhận từng mục.

Mẫu ưu tiên lỗi cấu trúc nên tỉ lệ nguyên nhân trong 40 mục không đại diện cho toàn bộ 1.009 episode. Đếm số mục đủ bằng chứng chỉ giúp kiểm tra hồ sơ. Độ đúng của từng kết luận còn phụ thuộc vào phép đo dùng để loại trừ giả thuyết khác.
