# Báo cáo cá nhân · Day 28

- Phùng Danh Khoa · 2A202603206
- Nhóm ABCDE · P3 – Trưởng sửa nhãn

## Việc đã thực hiện

Dùng mã ABCDE theo báo cáo P1. Mẫu 40 episode do evalkit sinh trùng cả nội dung và thứ tự với giao diện lớp. Cần đối chiếu lần cuối với mẫu P2 khi hợp nhất.

**T4.** Đã duyệt phần phân loại cho mục 17–24 gồm 7 episode đổi ID và 1 episode lệch kích thước. Trong 7 episode đổi ID, có 5 trường hợp ID dự đoán đổi trên cùng track nhãn và 2 trường hợp một ID dự đoán khớp với các ID nhãn khác nhau. Hai trường hợp sau cần kiểm tra xem hai vật có cùng xuất hiện trước khi cân nhắc gộp nhãn. Bản dành cho P2 có 8/8 mục kèm số đo.

Đã duyệt 5 nhận định độc lập cho mục 25–29 để phản biện P4. Cả 5 đều là lỗi bỏ sót. Có 4/5 mục có trung vị dưới 5 điểm LiDAR trong hộp và 2/5 mục gần khoảng đứt dữ liệu. Hai nhóm có thể trùng nhau. Cần so số điểm trước và sau khoảng đứt, đồng thời đếm các track khác bị lỗi cùng lúc để phân biệt tín hiệu thưa với lỗi quy trình. Chưa nhận kết quả của P4 để đối chiếu.

**T5.** [Bản sửa nhãn đã duyệt](../../ket-qua/fixes.csv) gồm 12/30 thao tác, đều là `set_yaw` trên 12 track khác nhau. Bộ lọc xét ba frame liên tiếp cùng class, không đi qua khoảng đứt, mỗi hộp có ít nhất 5 điểm LiDAR. Góc ở giữa lệch trên 163° so với cả hai bên trong khi hai hướng lân cận lệch dưới 12°. Đảo hướng π radian giữ nguyên vùng phủ của hộp. Không dùng hướng dự đoán v2 để chọn góc sửa.

Bộ kiểm tra của giao diện chấp nhận 12/12 dòng. Không có thao tác tách hay gộp làm thay đổi ID. Số điểm trong hộp chỉ xác nhận có tín hiệu tại vị trí đó. Một hộp quay 180° vẫn phủ cùng tập điểm, nên phải xét thêm hướng ở các frame lân cận. Chưa có điểm cải thiện sau sửa.

## Kiểm chứng và điều đã học

Chạy lại `python -m evalkit --metrics all` cho v1 và v2, có và không có `--consecutive-idsw`, cho kết quả trùng [bảng tổng hợp P1](https://github.com/QuVinh123/K5-L2-Day28-NhomABCDE-Triage-Student/blob/eac472b03c1bda67500b9d742c82c528f819daee/ket-qua/metrics_repro.md). Theo [cách đếm mặc định](../../evalkit/core.py#L236-L262), evalkit so ID dự đoán hiện tại với ID ở lần khớp gần nhất trên cùng track nhãn. Tùy chọn `--consecutive-idsw` chỉ tính khi hai lần khớp cách nhau đúng một frame. Lấy số mặc định trừ số liền kề cho biết số lần đổi ID qua khoảng gián đoạn khớp.

| Số lần đổi ID trên 5 sequence | v1 | v2 | Chênh lệch |
| --- | ---: | ---: | ---: |
| Tất cả | 49 | 94 | +45 |
| Hai frame liền kề | 27 | 51 | +24 |
| Qua khoảng gián đoạn | 49 − 27 = 22 | 94 − 51 = 43 | +21 |

Như vậy, 21/45 (46,7%) mức tăng IDSW đến từ các lần khớp không liền kề. Ngay cả khi chỉ xét hai frame liên tiếp, v2 vẫn tăng 24 lần đổi ID. Hai phần cộng lại bằng 45, khớp với chênh lệch tổng.

Điểm cần lưu ý khi sửa nhãn là một lần đổi ID dự đoán có thể xảy ra khi mô hình bắt lại cùng một vật sau khi mất dấu. Khoảng trống giữa hai lần khớp cũng chưa chứng minh cảm biến mất dữ liệu. Trước khi đề xuất gộp track, cần kiểm tra cụm điểm LiDAR, hướng chuyển động và kích thước ở hai đầu khoảng trống. Nếu hai vật xuất hiện đồng thời ở hai vị trí khác nhau thì loại bỏ đề xuất gộp. Sau khi tách hoặc gộp, cần rà lại ID mà các thao tác tiếp theo tham chiếu.

Codex hỗ trợ viết bộ lọc chạy cục bộ, soạn bản nháp và phân tích số tổng hợp. Đã kiểm lại bằng evalkit, so thứ tự mẫu với giao diện lớp và thử xuất lại cả JSON lẫn CSV. Phiếu duyệt P3 ghi nhận đã đồng ý 8 mục phân loại, 12 đề xuất sửa hướng và 5 nhận định độc lập dành cho phần phản biện.
