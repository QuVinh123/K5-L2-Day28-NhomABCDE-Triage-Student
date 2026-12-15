# Cắt lát — Nhóm ABCDE

Mỗi ô recall ghi cả tỉ lệ và tử số / mẫu số (`a/b`), dùng cùng tập `6816` hộp nhãn và giao thức `BEV IoU ≥ 0,3` không xét class cho cả v1 và v2 (`lab_match >= 0`). Lát có mẫu số dưới `30` được ghi rõ **ít mẫu**.

## 1. Bảng cắt lát tổng hợp (v1 vs v2)

| Nhóm lát | Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ (v2 − v1) | Nhận xét |
| --- | --- | --- | --- | --- | ---: | --- |
| **Khoảng cách** | Khoảng cách 0–10 m | `hypot(x, y) < 10 m` từ tâm hộp nhãn tới xe ego | 92,3% (492/533) | 91,2% (486/533) | −1,1 điểm % | Cao và ổn định ở cả hai bản |
| Khoảng cách | Khoảng cách 10–20 m | `10 ≤ hypot(x, y) < 20 m` | 89,2% (1044/1171) | 80,8% (946/1171) | **−8,4 điểm %** | **Suy giảm mạnh nhất theo khoảng cách** (−98 TP, phần lớn do Class 5) |
| Khoảng cách | Khoảng cách 20–40 m | `20 ≤ hypot(x, y) < 40 m` | 84,0% (2234/2660) | 79,0% (2101/2660) | **−5,0 điểm %** | Suy giảm mạnh thứ hai (−133 TP, phần lớn do Class 5) |
| Khoảng cách | Khoảng cách ≥ 40 m | `hypot(x, y) ≥ 40 m` (riêng `≥ 60 m`: v1 `73,1% (580/793)` vs v2 `73,0% (579/793)`) | 78,0% (1913/2452) | 77,7% (1905/2452) | −0,3 điểm % | Gần như không đổi giữa v1 và v2; thấp ở cả hai bản do điểm thưa ở xa |
| **Class** | Class 1 | Nhãn `cls = 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 điểm % | Chiếm 67,4% dữ liệu; gần như giữ nguyên (−21 TP) |
| Class | Class 2 | Nhãn `cls = 2` | 91,0% (202/222) | 91,0% (202/222) | 0,0 điểm % | Không đổi hoàn toàn |
| Class | Class 3 | Nhãn `cls = 3` (xe lớn) | 80,6% (125/155) | 80,6% (125/155) | 0,0 điểm % | Recall không đổi nhưng v2 co chiều dài trung vị còn 6,3–7,7 m so với 10,0–12,5 m của nhãn & v1 |
| Class | Class 4 | Nhãn `cls = 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 điểm % | Giảm nhẹ (−14 TP), nhưng IDSW tăng từ 2 lên 11 |
| Class | **Class 5** | Nhãn `cls = 5` | **84,5% (441/522)** | **44,3% (231/522)** | **−40,2 điểm %** | **Lát làm đổi ngược kết luận:** riêng Class 5 chiếm **210/245 (85,7%)** tổng số hộp v2 bị mất! |
| **Số điểm LiDAR** | **0 điểm LiDAR** | `n_points = 0` (`src=label` trong `support.csv`) | 7,1% (46/649) | 6,9% (45/649) | −0,2 điểm % | Cực thấp ở cả hai bản; chiếm 603/1133 (53,2%) tổng miss chung v1 & v2 (SNS + nhãn ma LBL) |
| Số điểm LiDAR | 1–7 điểm LiDAR | `1 ≤ n_points ≤ 7` (`src=label`) | 11,3% (27/239) | 10,9% (26/239) | −0,4 điểm % | Thấp ở cả hai bản do tín hiệu LiDAR quá thưa (SNS) |
| Số điểm LiDAR | **< 8 điểm LiDAR trong hộp** | `n_points < 8` (`src=label`, gộp `0` và `1–7` điểm) | **8,2% (73/888)** | **8,0% (71/888)** | −0,2 điểm % | Thấp đồng loạt ở cả hai bản; chỉ chiếm 2/245 hộp v2 mất thêm |
| Số điểm LiDAR | 8–19 điểm LiDAR | `8 ≤ n_points ≤ 19` (`src=label`) | 93,8% (1010/1077) | 91,5% (985/1077) | −2,3 điểm % | Nhảy vọt >91% khi đủ điểm; v2 bắt đầu tụt nhẹ |
| Số điểm LiDAR | 20–49 điểm LiDAR | `20 ≤ n_points ≤ 49` (`src=label`) | 91,5% (1353/1479) | 85,3% (1262/1479) | **−6,2 điểm %** | Đủ điểm rõ ràng nhưng v2 vẫn mất −91 TP |
| Số điểm LiDAR | ≥ 50 điểm LiDAR | `n_points ≥ 50` (`src=label`) | 96,3% (3247/3372) | 92,5% (3120/3372) | −3,8 điểm % | Rất nhiều điểm LiDAR nhưng v2 vẫn mất −127 TP (tổng `≥ 8` điểm: v2 mất **243/245 = 99,2%** TP!) |
| **Thời gian & khoảng đứt** | Gần khoảng đứt dữ liệu | Trong cửa sổ `evalkit` `[g−2, g+1]` quanh mỗi khoảng đứt `ego=null` (12 khoảng đứt ở seq 02–05) | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 điểm % | Nếu xét `±1` frame quanh `g`: v1 `88,8% (757/852)` vs v2 `85,2% (726/852)` (−3,6 điểm %); cục bộ bùng nổ nặng ở `seq03` ngay sau `g=21` (xem mục 4) |
| Thời gian & khoảng đứt | Ngoài khoảng đứt dữ liệu | Ngoài cửa sổ `[g−2, g+1]` | 82,2% (4715/5739) | 78,7% (4515/5739) | −3,5 điểm % | 200/245 hộp v2 mất thêm và 85/94 IDSW nằm ngoài khoảng đứt |
| Vị trí sequence | Đầu sequence (f0–19) | `0 ≤ frame ≤ 19` | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm % | Cao nhất, nhưng v2 tụt mạnh (−117 TP) |
| Vị trí sequence | Giữa sequence (f20–39) | `20 ≤ frame ≤ 39` | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm % | Chứa đoạn lệch frame `seq03 f22–30` và mất điểm `seq04 f19–24` |
| Vị trí sequence | Cuối sequence (f40–59) | `40 ≤ frame ≤ 59` | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 điểm % | Thấp nhất ở cả hai bản do các đợt mất điểm LiDAR (`seq03 f46–50`, `seq05 f42–47`) |
| **Lát tự chọn** | Trạng thái chuyển động | Tốc độ bù ego `< 1 m/s` (đứng yên/chậm) vs `≥ 1 m/s` (đang chạy) | Đỗ: 81,7% (1543/1888) · Chạy: 85,0% (3617/4255) | Đỗ: 76,4% (1442/1888) · Chạy: 82,1% (3493/4255) | Đỗ: −5,3 điểm % · Chạy: −2,9 điểm % | Cả xe đỗ lẫn xe chạy đều tụt; nhóm đứng yên/chậm giảm mạnh hơn |

## 2. Lát chéo `Class 5 × Khoảng cách` (bóc tách nguyên nhân tụt 10–40 m)

| Lát chéo | Recall v1 (a/b) | Recall v2 (a/b) | Δ (v2 − v1) | Ghi chú |
| --- | --- | --- | ---: | --- |
| Class 5 · 0–10 m *(ít mẫu, b = 14 < 30)* | 92,9% (13/14) | 92,9% (13/14) | 0,0 điểm % | Ít mẫu (< 30), chưa đủ kết luận riêng nhưng không tụt |
| **Class 5 · 10–20 m** | **91,5% (108/118)** | **18,6% (22/118)** | **−72,9 điểm %** | Tụt sập −86 TP |
| **Class 5 · 20–40 m** | **89,7% (217/242)** | **38,4% (93/242)** | **−51,2 điểm %** | Tụt sập −124 TP |
| Class 5 · ≥ 40 m | 69,6% (103/148) | 69,6% (103/148) | 0,0 điểm % | Hoàn toàn không đổi |
| Class 1–4 · 10–20 m | 88,9% (936/1053) | 87,7% (924/1053) | −1,1 điểm % | Gần như ổn định |
| Class 1–4 · 20–40 m | 83,4% (2017/2418) | 83,0% (2008/2418) | −0,4 điểm % | Gần như ổn định |

## 3. Trả lời hai câu hỏi trọng tâm

### Lát nào suy giảm nhiều nhất từ v1 sang v2?

- **Suy giảm mạnh nhất là `Class 5`:** tụt **`−40,2` điểm phần trăm**, từ `84,5% (441/522)` xuống `44,3% (231/522)`, xảy ra đồng loạt trên **cả 5 sequence** (`seq01: −48,3 điểm % (132→59/151)`, `seq02: −47,2 điểm % (96→45/108)`, `seq03: −38,3 điểm % (70→34/94)`, `seq04: −42,5 điểm % (59→28/73)`, `seq05: −19,8 điểm % (84→65/96)`).
- Khi cắt chéo theo khoảng cách, **100% phần tụt của `Class 5` (`−210/210` hộp) tập trung trọn vẹn trong dải `10–40 m`**: `10–20 m` tụt `−72,9` điểm % (`108→22/118`) và `20–40 m` tụt `−51,2` điểm % (`217→93/242`), trong khi `< 10 m` (`13/14`, ít mẫu) và `≥ 40 m` (`103/148`) giảm `0,0` điểm %. Điều này cũng giải thích gần như toàn bộ mức tụt ở lát khoảng cách `10–20 m` (`−8,4` điểm %) và `20–40 m` (`−5,0` điểm %); loại `Class 5` ra thì `Class 1–4` chỉ giảm `0,3–1,2` điểm %.
- Quan trọng hơn: **`243/245` (`99,2%`) hộp bị mất từ v1 sang v2 có `≥ 8` điểm LiDAR** (riêng `≥ 20` điểm chiếm `218/245`). Trên **cùng bộ nhãn**, việc v2 bỏ sót `210` hộp `Class 5` rõ điểm ở cự ly trung bình mà v1 đã phát hiện tốt là **bằng chứng trực tiếp bác bỏ tuyên bố của đội mô hình rằng toàn bộ suy giảm là do lỗi nhãn**, chỉ mạnh về lỗi mô hình (`MDL`).

### Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **`< 8` điểm LiDAR trong hộp (`8,2% [73/888]` ở v1 và `8,0% [71/888]` ở v2, `Δ = −0,2` điểm %):** riêng nhóm `0` điểm LiDAR có tới `649` hộp nhãn (`7,1%` v1 / `6,9%` v2), chiếm `603/1133` (`53,2%`) tổng số lỗi bỏ sót chung của cả hai bản. Khi hộp có `≥ 8` điểm, recall v1 lập tức đạt `94,6% (5610/5928)`. Nhóm `< 8` điểm chủ yếu phản ánh **che khuất / mất điểm cảm biến (`SNS`)** hoặc **hộp nhãn thiếu điểm / lệch (`LBL`/`PRC`)**, không phải suy giảm riêng của v2.
- **Cự ly xa `≥ 60 m` (`73,1% [580/793]` v1 và `73,0% [579/793]` v2, `Δ = −0,1` điểm %):** cả hai bản cùng suy giảm do mật độ tia LiDAR thưa dần ở xa (`SNS`).
- **Cuối sequence `f40–59` (`76,9% [1448/1884]` v1 vs `74,6% [1406/1884]` v2):** thấp ở cả hai bản chủ yếu do các đợt mất điểm LiDAR đồng loạt cuối chuỗi ở `seq03` và `seq05` (mục 4).

## 4. Phân tích theo thời gian, khoảng đứt dữ liệu và các cụm lỗi đồng thời

Tổng hợp 12 khoảng đứt `ego=null` ở 4 sequence (`seq01`: không có; `seq02`: `f28, 49, 52`; `seq03`: `f5, 21`; `seq04`: `f4, 7`; `seq05`: `f3, 20, 26, 29, 36`):

1. **Cụm lỗi `PRC` điển hình ngay sau khoảng đứt — `sequence_03`, `f22–30` (9 frame liên tiếp sau `gap f21`):**
   - Trước và ngay tại `f21`, recall bình thường (`f20: v1 95,8% [46/48], v2 83,3% [40/48]`; `f21: v1 96,2% [51/53], v2 90,6% [48/53]`).
   - Sang `f22–30`, recall của **cả v1 và v2 cùng sụp xuống `7,6% (9/118)`** (riêng `f22` chỉ còn `5,7% [2/35]`, `f23` còn `4,2% [1/24]`) đồng thời bùng nổ FP ngang số GT (`f22: 33 miss + 34 fp`; `f23: 23 miss + 29 fp`). Chỉ riêng 9 frame này tạo ra **`130/137` (`94,9%`) tổng FP của `seq03` ở v1** và **`126/144` (`87,5%`) ở v2** (cũng là lý do duy nhất kéo Precision `seq03` xuống `85–86%`).
   - **Kiểm chứng dịch khung thời gian:** khi khớp hộp nhãn `L[f]` với dự đoán `P[f+1]` trên đoạn `f22–30`, tỷ lệ khớp vọt từ `10/118 (8,5%)` lên **`109/118 (92,4%)`** (`f24–30` khớp `100%`: `16/16, 10/10, 6/6, 5/5, 5/5, 6/6, 11/11`), rồi tự trở về khớp `f+0` tại `f31` (`11/11`). Đây là dấu hiệu rõ ràng của **lỗi quy trình lệch 1 frame (`PRC`) sau khoảng đứt `f21`**, tác động như nhau lên cả v1 và v2.
   - Lưu ý: nếu nhìn toàn cục 12 khoảng đứt gộp chung (`89,9% → 85,7%`), tín hiệu `PRC` của `seq03 f22–30` bị pha loãng bởi 11 khoảng đứt còn lại (nơi recall vẫn giữ `82%–100%`). Do đó phải soi từng khoảng đứt theo chuỗi thời gian, không chỉ đọc trung bình gộp.

2. **Bốn cụm lỗi `SNS` (mất điểm LiDAR đồng loạt trên nhiều track, không gắn trực tiếp với khoảng đứt, ảnh hưởng giống hệt v1 & v2):**
   - `sequence_03`, `f46–50`: recall v1 và v2 cùng tụt về **`35,1% (34/97)`**; `67/97 (69,1%)` hộp nhãn có `0` điểm LiDAR (đến `f51` phục hồi `0/18` hộp `0` điểm, recall bật lại `83,3% [15/18]`).
   - `sequence_04`, `f10–12`: recall v1 và v2 cùng tụt về **`44,6% (33/74)`**, `0` FP; `40/74 (54,1%)` hộp có `0` điểm LiDAR (sau khi `f9` chỉ có `1/25` hộp `0` điểm).
   - `sequence_04`, `f19–24`: recall `57,4% (171/298)` ở v1 và `53,7% (160/298)` ở v2; `126/298 (42,3%)` hộp có `0` điểm (đỉnh `f24`: `28/52` hộp `0` điểm, tập trung cung góc `+12°..+112°`), rồi sang `f25` bật lại `96,9% (31/32)` với `0` hộp `< 8` điểm.
   - `sequence_05`, `f42–47`: recall v1 và v2 cùng ở mức **`58,2% (110/189)`**, `0` FP; `76/189 (40,2%)` hộp có `0` điểm (riêng `f45–46` tới `37/61` hộp `0` điểm, gom trọn trong cung góc `+69°..+179°`).

3. **IDSW tăng mạnh (`49 → 94`, `+45`) KHÔNG tập trung quanh khoảng đứt:**
   - Trong `94` lần IDSW của v2, có tới **`85/94` (`90,4%`) xảy ra ngoài cửa sổ khoảng đứt** (v1 là `43/49`, tăng gần gấp đôi từ `43 → 85`), trải đều trên `Class 1` (`39 → 66`), `Class 4` (`2 → 11`) và `Class 5` (`0 → 7`). Do đó sự gia tăng IDSW chủ yếu xuất phát từ bộ theo dõi v2 (`MDL`) kết hợp một phần nhỏ lỗi ID nhãn sẵn có (`LBL`) cần xác minh ở T4.
