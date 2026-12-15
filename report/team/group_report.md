# Báo cáo gửi đội mô hình — Nhóm ABCDE

Báo cáo một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Kiểm chứng độc lập trên cùng tập `6.816` hộp nhãn khẳng định mô hình v2 suy giảm thực chất so với v1: Recall gộp giảm `−3,6` điểm % (`83,4% → 79,8%`, mất đúng `245` TP và không cứu thêm hộp nào) và IDSW tăng gần gấp đôi (`49 → 94`, `+45`), bác bỏ nhận định quy toàn bộ suy giảm cho nhãn. Nguyên nhân chủ yếu là lỗi mô hình v2 (`MDL`) tập trung trên `Class 5` ở cự ly `10–40 m` (`210/245` TP bị mất), đi kèm lỗi quy trình lệch 1 frame (`PRC`) tại `sequence_03 f22–30`, 4 cụm mất điểm LiDAR cục bộ (`SNS`) và 12 lỗi lật hướng nhãn `180°` (`LBL`).

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = `83,4%` (`5683 / 6816`), v2 = `79,8%` (`5438 / 6816`). Chênh lệch = `−3,6` điểm phần trăm (`−245` TP; đối chiếu hộp-theo-hộp cho thấy `245` hộp chuyển từ `v1 TP → v2 FN` và `0` hộp `v1 FN → v2 TP`). Precision v1 = `96,8%` (`5683 / 5869`) → v2 = `95,9%` (`5438 / 5673`, chênh `−0,97` điểm %; `186 → 235` FP).

| Nguyên nhân | Số episode trong mẫu v2 (`ABCDE`) | Số đã phân loại dùng làm mẫu số | Ghi chú tổng hợp T4 |
| --- | ---: | ---: | --- |
| MDL | 23 | 40 | Chiếm 57,5% mẫu 40 (chủ yếu đổi ID dự đoán, bỏ sót `Class 5` rõ điểm, co kích thước `Class 3`) |
| LBL | 6 | 40 | Chiếm 15,0% mẫu 40 (nhảy bước dịch tâm > 2 m, tách/lệch ID nhãn, sai class hoặc thiếu điểm) |
| SNS | 9 | 40 | Chiếm 22,5% mẫu 40 (mất điểm LiDAR theo cung góc, < 8 điểm trong hộp) |
| PRC | 2 | 40 | Chiếm 5,0% mẫu 40 (cụm lỗi gần khoảng đứt `sequence_03 f22–30`, lệch 1 frame) |

*Lưu ý đối chiếu T4:* Số phân bố trên tổng hợp từ `40/40` mục có bằng chứng bằng số do P2 kiểm tra trên bộ 40 episode (trích từ 1.009 episode của v2 theo mã `ABCDE`). Điểm lệch duy nhất trong báo cáo thành viên là phạm vi `01–08` (P1 ghi `6 MDL, 1 LBL, 1 SNS`; P2 ghi `7 MDL, 1 LBL`), cần đối chiếu lại `triage.json` bản cuối trước khi khóa nộp.

**Giới hạn khi quy phần chênh lệch recall:** Chưa đủ chứng cứ để quy trực tiếp tỷ trọng phần giảm `−3,6` điểm % cho từng nguyên nhân chỉ từ mẫu 40 episode, vì hàm lấy mẫu của công cụ ưu tiên các loại lỗi cấu trúc (`id`, `cls`, `yaw`, `size`) thay vì lấy mẫu ngẫu nhiên đại diện toàn bộ `1.009` episode của v2; ngoài ra có thể còn tồn tại đồng thời nhiều giả thuyết trên một số ca (ví dụ nhóm `649` hộp `0` điểm LiDAR giao thoa giữa `SNS` và nhãn thừa `LBL`). Tuy nhiên, đối chiếu trực tiếp toàn bộ `6.816` hộp nhãn giữa v1 và v2 cho thấy `243/245 (99,2%)` TP mất thêm có `≥ 8` điểm LiDAR (`218/245` có `≥ 20` điểm) và `210/245 (85,7%)` rơi vào `Class 5` dải `10–40 m`, đủ cơ sở khẳng định phần suy giảm thuần từ v1 sang v2 chủ yếu thuộc `MDL`, trong khi `PRC` và `SNS/LBL` tạo nền lỗi chung cho cả hai bản.

## Căn cứ sửa nhãn

Nhóm đã bàn giao `ket-qua/fixes.csv` gồm **12/30** thao tác hợp lệ (đều là `set_yaw` trên 12 track khác nhau: 3 ở `sequence_01`, 5 ở `sequence_02`, 3 ở `sequence_03`, 1 ở `sequence_05`; đạt 12/12 kiểm tra định dạng giao diện, không có thao tác tách/gộp làm đổi ID).

- **Thao tác dòng 1–12 (`set_yaw`, đảo hướng `π` rad):** Mỗi hộp nhãn ở frame giữa thỏa đồng thời: (1) thuộc chuỗi 3 frame liên tiếp cùng class, không đi qua khoảng đứt `ego=null`; (2) mỗi hộp có `≥ 5` điểm LiDAR xác nhận có vật thể; (3) hướng nhãn ở frame giữa lệch `> 163°` so với cả hai frame liền trước và liền sau, trong khi hai frame lân cận lệch nhau `< 12°`. Việc xoay `180°` giữ nguyên hoàn toàn vùng phủ điểm LiDAR của hộp và không dùng dự đoán v2 để chọn góc sửa.
- **Chất lượng nhãn khôi phục:** Chưa có điểm đánh giá sau sửa từ coach (nộp một lần ở mốc phút 110).
- **Khuyến nghị phần không sửa trong `fixes.csv`:** Kiểm tra độc lập các hộp nhãn có `0` điểm LiDAR (`649` hộp, trong đó `603` hộp bị cả v1 và v2 bỏ sót) theo bản đồ cung góc LiDAR để tách nhãn ma (`LBL`) khỏi che khuất (`SNS`), và chỉ gộp các track nghi ngờ đổi ID sau khi xác minh hai ID không xuất hiện đồng thời trên cùng frame.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL** (v2 bỏ sót nặng `Class 5` cự ly gần–trung) | `Class 5` tụt `−40,2` điểm % (`441/522 = 84,5% → 231/522 = 44,3%`), chiếm `210/245 (85,7%)` tổng TP mất; `100%` tập trung ở `10–20 m` (`−72,9` điểm %, `108→22/118`) và `20–40 m` (`−51,2` điểm %, `217→93/242`); `243/245 (99,2%)` hộp mất có `≥ 8` điểm LiDAR. | Kiểm tra lại dữ liệu huấn luyện, cấu hình anchor/NMS và ngưỡng tin cậy cho `Class 5` ở dải `10–40 m` trên bản v2. | **P0** |
| 2 | **MDL** (suy giảm tracker, co kích thước `Class 3` & lệch class) | IDSW tăng `49 → 94` (`+45`: `+24` trên frame liền kề `27→51`, `+21` qua gián đoạn `22→43`); `85/94 (90,4%)` IDSW xảy ra ngoài khoảng đứt. Với `Class 3` (`125` hộp cùng khớp), chiều dài trung vị v2 co còn `6,26–7,73 m` so với `9,98–12,50 m` ở nhãn & v1. Lệch class tăng gấp đôi (`41 → 81` hộp). | Sửa bộ liên kết track của tracker v2 (đặc biệt `Class 1, 4, 5`) và rà lại đầu ra hồi quy kích thước `Class 3` cùng nhánh phân loại trước khi phát hành lại. | **P0** |
| 3 | **PRC** (lệch 1 frame sau khoảng đứt dữ liệu) | Tại `sequence_03 f22–30` (sau gap `f21`), recall cả hai bản cùng sụp về `7,6% (9/118)`, tạo ra `130/137 (94,9%)` FP của `seq03` ở v1 và `126/144 (87,5%)` ở v2. Dịch khớp `L[f]` sang `P[f+1]` đẩy tỷ lệ khớp từ `7,6% (9/118)` ở cả hai bản lên `93,2% (110/118)` ở v1 và `92,4% (109/118)` ở v2. | Khắc phục đồng bộ timestamp giữa nhãn và luồng dự đoán quanh các khoảng đứt `ego=null` trong pipeline đánh giá/xử lý dữ liệu `sequence_03`. | **P1** |
| 4 | **SNS / LBL** (mất điểm LiDAR cục bộ & lỗi lật hướng nhãn) | `888` hộp `< 8` điểm LiDAR đạt recall ~`8%` ở cả hai bản (`73/888 = 8,2%` v1 vs `71/888 = 8,0%` v2), tập trung tại 4 cụm mất điểm cung góc (`seq03 f46–50`: `35,1%`; `seq04 f10–12`: `44,6%`; `seq04 f19–24`: `57,4%`/`53,7%`; `seq05 f42–47`: `58,2%`). Ngoài ra ghi nhận `12` lỗi lật hướng `180°` ở nhãn (`set_yaw`). | Rà soát phần cứng/đồng bộ quét LiDAR ở các cung góc mất tia trên `seq03–05`; lọc hoặc gắn cờ hộp `0` điểm và bổ sung rule kiểm hướng liên tục trong CVAT. | **P1–P2** |

## Recall có trọng số theo class

Chọn bộ trọng số dương giữ nguyên cho cả v1 và v2: **`Class 1, 2, 3 = 1`**; **`Class 4, 5 = 2`** (nhân đôi trọng số cho nhóm đối tượng nhỏ/dễ tổn thương và dễ suy giảm khi đổi mô hình).

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | ---: | ---: | ---: |
| v1 | `7231` | `8658` | **83,5%** (`83,52%`) |
| v2 | `6762` | `8658` | **78,1%** (`78,10%`) |

- **So với recall thường:** Mức chênh lệch `v2 − v1` nới rộng từ **`−3,6` điểm %** (`83,4% → 79,8%`) lên **`−5,4` điểm %** (`83,5% → 78,1%`), do suy giảm nặng nhất của v2 rơi đúng vào `Class 5` (trọng số `2`, giảm `−40,2` điểm %).
- **IDSW (báo riêng theo số lần đổi ID):** v1 = **`49`** (`27` liền kề, `22` qua gián đoạn) → v2 = **`94`** (`51` liền kề, `43` qua gián đoạn), tăng **`+45` lần** (`+91,8%`).

## Quyết định: Rework (v2 và pipeline `sequence_03`) / Hold (nhãn `0` điểm & cụm `SNS`) — điều kiện: giữ v1 làm baseline và chỉ tái kiểm v2 sau khi khắc phục tụt recall `Class 5`, IDSW, kích thước `Class 3` và lệch đồng bộ `seq03`

Chi tiết trong `ket-qua/decision.md`.
