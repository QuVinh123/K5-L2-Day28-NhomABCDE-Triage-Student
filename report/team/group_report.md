# Báo cáo gửi đội mô hình · ABCDE

## Quyết định

**Rework v2.** Giữ v1 làm mốc đối chiếu vì v2 mất 245 hộp mà v1 đã ghép đúng, không khôi phục thêm hộp nào và tăng 45 lần đổi ID.

## Kết quả trên 5 sequence

Nhóm khớp theo BEV IoU ≥ 0,3, không xét class. Nhóm đặt trọng số 1 cho lớp 1–3 và 2 cho lớp 4–5 để tăng ảnh hưởng của hai lớp ít gặp hơn lớp 1 và có mức giảm đáng chú ý. Đây là phép thử độ nhạy trên cùng tập nhãn.

| Chỉ số | v1 | v2 | Thay đổi |
| --- | ---: | ---: | ---: |
| Recall | 5.683/6.816 (83,4%) | 5.438/6.816 (79,8%) | −3,6 điểm % |
| Recall có trọng số | 7.231/8.658 (83,5%) | 6.762/8.658 (78,1%) | −5,4 điểm % |
| Precision | 5.683/5.869 (96,8%) | 5.438/5.673 (95,9%) | −0,97 điểm % |
| IDSW | 49 | 94 | +45 |

## Phân loại mẫu v2

| Giả thuyết | Bản độc lập của P5 | Bản P2 báo cáo trước đối chiếu |
| --- | ---: | ---: |
| MDL – mô hình | 24/40 | 23/40 |
| LBL – nhãn | 4/40 | 6/40 |
| SNS – cảm biến | 7/40 | 9/40 |
| PRC – quy trình | 5/40 | 2/40 |

P5 kiểm tra lại 40 mục bằng số liệu và phép dịch thời gian. Cần đối chiếu mã từng mục với bản gốc P2. Mẫu ưu tiên lỗi cấu trúc trong 1.009 episode v2, nên chưa đủ chứng cứ để quy phần chênh lệch recall theo tỷ lệ trên.

## Phát hiện và hành động

| Ưu tiên | Bằng chứng | Việc cần làm |
| --- | --- | --- |
| P0 · Phát hiện | Lớp 5 ở 10–40 m chiếm 210/245 hộp mất thêm. Recall toàn lớp giảm từ 441/522 xuống 231/522. | Đội mô hình rà ngưỡng phát hiện và kiểm lại lớp 5 trên tập độc lập. |
| P0 · Theo dõi | Ngay cả khi chỉ xét hai frame liền kề, IDSW tăng từ 27 lên 51. | Kiểm tra ghép ID khi hai vật đi sát nhau và sau khi mất dấu. |
| P1 · Đồng bộ | Trên đoạn lỗi của sequence_03, cả hai bản khớp 9/118. Dịch dự đoán một frame cho 110/118 ở v1 và 109/118 ở v2. | Kiểm timestamp trước khi sửa nhãn. Trong mẫu P5, phép dịch khôi phục 21/23 lượt ghép ở 5 mục nghi PRC. |

## Căn cứ sửa nhãn

Thao tác 1–12 trong `fixes.csv` đảo hướng π radian trên 12 track. Ba frame liên tiếp cùng lớp, không qua khoảng đứt và đều có ít nhất 5 điểm LiDAR. Hướng giữa lệch hơn 163° so với hai bên, trong khi hai bên lệch dưới 12°. Số điểm xác nhận có tín hiệu. Tính liên tục của hướng là căn cứ sửa vì xoay 180° giữ nguyên vùng phủ. Chưa có điểm khôi phục từ coach.

Đề xuất chỉ xét lại v2 khi recall lớp 5 đạt ít nhất 84% và IDSW không quá 49 trên tập đối chiếu tương đương sau khi sửa đồng bộ. Xem [quyết định chi tiết](../../ket-qua/decision.md).
