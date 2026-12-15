# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603028
- **Họ và tên:** Đinh Quốc Tiến
- **Mã nhóm và vai trò:** `ABCDE` (`NhomABCDE`, lớp `K5-L2`) · **P1 – Trưởng đánh giá** (phụ trách T2–T3, nhánh `feat/p1-tien-metrics-slices`; phân loại mục `01–08` và phản biện mục `09–13` trong mẫu 40 episode ở T4)

## Việc đã thực hiện

1. **T1 · Thiết lập môi trường & kiểm tra dữ liệu:** Cài phụ thuộc `requirements.txt`, giải nén `student_pack/` ngoài Git và chạy `python check_setup.py` đạt trạng thái `Sẵn sàng.` (không có tệp ngoài danh sách phát).
2. **T2 · Tái lập số liệu v1 và v2 ([ket-qua/metrics_repro.md](../ket-qua/metrics_repro.md)):**
   - Chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all`, tái lập khớp 100% toàn bộ số công bố trong `model_report.json` (v1 Recall `83,4% [5683/6816]`, Precision `96,8% [5683/5869]`, IDSW `49`, Frag `207`; v2 Recall `79,8% [5438/6816]`, Precision `95,9% [5438/5673]`, IDSW `94`, Frag `225`).
   - Chạy kiểm thử độ nhạy theo ngưỡng BEV IoU (`0,3`, `0,5`, `0,7`), đếm IDSW trên frame liền kề (`--consecutive-idsw`), đối chiếu khớp đúng class (`class-aware`) và so sánh micro vs macro pooling.
   - Bàn giao thêm chỉ số **Recall có trọng số theo class** tham khảo cho P4 (ví dụ trọng số `2` cho `Class 4–5`, `1` cho `Class 1–3`: v1 đạt `83,5% [7231/8658]`, v2 tụt xuống `78,1% [6762/8658]`, chênh lệch nới rộng từ `−3,6` lên `−5,4` điểm %).
3. **T3 · Cắt lát & phân tích theo thời gian ([ket-qua/slices.md](../ket-qua/slices.md)):**
   - Cắt recall v1 và v2 trên đầy đủ tử số/mẫu số theo khoảng cách (`0–10 m`, `10–20 m`, `20–40 m`, `≥ 40 m`, `≥ 60 m`), 5 class (`1–5`), số điểm LiDAR (`0`, `1–7`, `< 8`, `8–19`, `20–49`, `≥ 50`), khoảng đứt dữ liệu, vị trí trong sequence (`f0–19`, `f20–39`, `f40–59`), trạng thái chuyển động và lát chéo `Class 5 × khoảng cách`.
   - Phát hiện đoạn lệch 1 frame (`PRC`) kéo dài 9 frame sau khoảng đứt `f21` của `sequence_03` (`f22–30`), phân tách rõ với 4 cụm mất điểm LiDAR diện rộng (`SNS`) ở `seq03`, `seq04`, `seq05` và lỗi sụt giảm riêng của v2 trên `Class 5` (`10–40 m`) cùng lỗi co ngắn chiều dài `Class 3`.
4. **T4 · Phân loại 01–08 và phản biện 09–13 (gửi P2 và P5 qua kênh nội bộ):**
   - Hoàn thành phân loại 8 episode mục `01–08` theo mã nhóm đề xuất `ABCDE` (`6 MDL`, `1 LBL`, `1 SNS`) và chuẩn bị bộ bằng chứng định lượng phản biện cho 5 episode mục `09–13` (`2 LBL`, `2 MDL`, `1 SNS`), lưu nháp cục bộ ngoài Git tại `local/` để P2 hợp nhất vào `ket-qua/triage.json` sau khi chốt mã nhóm chung.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm chứng và cách kiểm:**
  - Khi tái lập số liệu gộp, kết quả khớp tuyệt đối báo cáo đội mô hình (`−3,6` điểm % Recall, `+45` IDSW). Tuy nhiên, để kiểm chứng tuyên bố *"nguyên nhân do nhãn và v2 ổn định hơn ở xe lớn"*, tôi đối chiếu từng cặp hộp v1 vs v2 trên cùng `6816` hộp nhãn và kiểm thử dịch khung thời gian `P[f+1]` tại `sequence_03`.
  - Kết quả định lượng cho thấy: (1) v2 làm mất đúng `245` TP (không cứu thêm hộp nào), trong đó `210/245 (85,7%)` thuộc `Class 5` ở dải `10–40 m` (`−72,9` điểm % ở `10–20 m` và `−51,2` điểm % ở `20–40 m`) và `243/245 (99,2%)` có `≥ 8` điểm LiDAR; (2) riêng `Class 3` (125 hộp cùng khớp hai bản), v2 co ngắn chiều dài trung vị còn `6,26–7,73 m` trong khi nhãn và v1 đều ở `9,98–12,50 m`; (3) ở `sequence_03 f22–30`, recall cả hai bản cùng rơi về `7,6% (9/118)` nhưng khi dịch sang `P[f+1]` tỷ lệ khớp tăng lên `93,2% (110/118)` ở v1 và `92,4% (109/118)` ở v2, chứng minh lỗi quy trình lệch 1 frame tạo ra `87,5%–94,9%` tổng FP của chuỗi này; (4) `888` hộp `< 8` điểm LiDAR có recall rất thấp ở cả hai bản (`8,2%` v1 vs `8,0%` v2), chủ yếu rơi vào 4 đợt mất điểm LiDAR cục bộ (`SNS`) và hộp nhãn không điểm (`LBL`).
  - **Cách kiểm lại khi dùng công cụ hỗ trợ:** Mọi số liệu trong `metrics_repro.md` và `slices.md` đều được tính lại trực tiếp bằng `python -m evalkit` và script cục bộ trên `student_pack/`, đối chiếu chéo tử số/mẫu số cộng lại đúng bằng `6816` GT, `5683` TP (v1) và `5438` TP (v2); không đưa ảnh chụp hay dữ liệu hộp VinFast lên công cụ bên ngoài.
- **Điều đã học:** Con số gộp toàn cục dễ che giấu hoàn toàn bản chất đa nguyên nhân: cùng một bức tranh *"recall giảm 3,6 điểm %"* thực chất là chồng chập của ít nhất ba cơ chế tách biệt — suy giảm nặng của **mô hình v2 (`MDL`)** ở `Class 5` cự ly `10–40 m`, lỗi **quy trình lệch frame (`PRC`)** sau khoảng đứt ở `sequence_03`, và vùng **mất điểm cảm biến (`SNS`) / lỗi nhãn (`LBL`)** ảnh hưởng chung cả hai bản. Chỉ khi cắt lát có tử số/mẫu số và đối chiếu theo chuỗi thời gian mới tránh được kết luận vội vàng khi đọc thẻ báo cáo tổng hợp.

## Exit ticket (3 câu cá nhân)

1. **Một phép đo phân biệt lỗi do nhãn (`LBL`) với lỗi do mô hình (`MDL`) khi cả hai cùng cho ra một episode `miss`, và vì sao:**
   - **Phép đo:** Kiểm tra **số điểm LiDAR trong hộp nhãn (`n_points` từ `support.csv` nguồn `label`) kết hợp đối chiếu trạng thái khớp của phiên bản `v1` trên cùng hộp và cùng frame**.
   - **Vì sao phân biệt được:** Nếu hộp nhãn có **đủ điểm LiDAR** (ví dụ `≥ 8` điểm — trên dữ liệu nhóm, `243/245` hộp v2 mất thêm nằm ở nhóm này), kích thước/quỹ đạo nhãn ổn định và **v1 đã phát hiện khớp** (`v1 TP → v2 FN`, điển hình như `Class 5` dải `10–40 m`), thì vật thể có thật và rõ tín hiệu nên lỗi bỏ sót là do **mô hình (`MDL`)**. Ngược lại, nếu hộp nhãn có **`0` điểm LiDAR** (trong khi vùng lân cận không mất tia cảm biến) hoặc hộp nhãn đột ngột nhảy kích thước/tọa độ bất hợp lý và **cả v1 lẫn v2 đều bỏ sót** (`603` hộp `0` điểm bị cả hai bản miss), khả năng cao là **hộp nhãn ma hoặc đặt sai vị trí (`LBL`)** (cần kiểm thêm cung góc mất điểm để loại trừ `SNS`).

2. **Vì sao dùng episode thay cho từng frame lỗi làm đơn vị phân tích? Ví dụ trong dữ liệu của nhóm mà đếm theo frame cho kết luận khác với đếm theo episode:**
   - **Vì sao:** Một nguyên nhân gốc đơn lẻ (một track bị kéo sai kích thước, một xe bị mất điểm LiDAR nhiều frame, hay một lần lệch frame quy trình) thường lặp lại trên hàng chục frame liên tiếp. Nếu đếm theo từng frame lỗi, các lỗi kéo dài theo thời gian sẽ bị nhân trọng số giả tạo, khiến đội kỹ thuật ưu tiên sai nguyên nhân; gộp theo **episode = (track × loại lỗi × khoảng frame)** phản ánh đúng số sự cố độc lập cần sửa.
   - **Ví dụ trong dữ liệu của nhóm:** Ở `sequence_03` đoạn `f22–30` ngay sau khoảng đứt `f21`, một sự cố quy trình lệch 1 frame duy nhất (`PRC`) tạo ra tới **`109` hộp nhãn bị miss và `126` hộp FP** trên hàng loạt track (khiến `sequence_03` trông như chuỗi có Precision tệ nhất `85,1%` và đóng góp phần lớn FP toàn bộ dữ liệu). Tương tự, một xe lớn `Class 3` bị v2 co ngắn suốt 12 frame đầu của `sequence_02` nếu đếm theo frame sẽ thành `12` lỗi kích thước rời rạc, nhưng gộp theo episode chỉ là **`1` episode lỗi hệ thống `MDL`** trên cùng một xe.

3. **Một kết luận của nhóm mà bạn chưa chắc chắn, và phép đo nào sẽ làm nó chắc chắn hơn:**
   - **Kết luận chưa chắc chắn:** Trong tổng số `649` hộp nhãn có `0` điểm LiDAR (`603` hộp bị cả v1 và v2 bỏ sót), hiện chưa thể tách chính xác tỷ lệ nào là **lỗi cảm biến / che khuất thật (`SNS`)** và tỷ lệ nào là **hộp nhãn ma / nhãn thừa do người gán (`LBL`)**, cũng như chưa thể quy chính xác toàn bộ mức giảm `−3,6` điểm % recall sang từng nguyên nhân chỉ từ mẫu 40 episode ưu tiên lỗi cấu trúc (`id/cls/yaw/size`).
   - **Phép đo làm chắc chắn hơn:** (a) Đối chiếu từng hộp `0` điểm với **cung góc mất điểm LiDAR cục bộ trên cùng frame** (nếu nhiều track cùng cung góc đột ngột về `0` điểm như `seq04 f19–24` hay `seq05 f42–47` thì là `SNS`, còn nếu hộp đơn lẻ `0` điểm nằm giữa vùng xung quanh vẫn dày điểm LiDAR hoặc kiểm thêm ảnh camera thấy khoảng trống thì là `LBL`); và (b) **đối chiếu toàn bộ `245` hộp chênh lệch `v1 TP → v2 FN` trên cấp độ từng hộp/frame** kết hợp lấy mẫu ngẫu nhiên không ưu tiên loại lỗi để ước lượng không chệch tỷ trọng từng nguyên nhân.
