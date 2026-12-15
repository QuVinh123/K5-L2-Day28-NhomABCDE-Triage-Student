# Báo cáo cá nhân · Day 28

- **MSSV:** *(điền MSSV nếu có trước khi khóa nộp)*
- **Họ và tên:** Trần Phạm Hoàng Phong (`@phonghoang30082004`)
- **Mã nhóm và vai trò:** `ABCDE` (`NhomABCDE`, lớp `K5-L2`) · **P4 – Trưởng báo cáo** (nhánh `feat/p4-phong-slide-report`, phụ trách chặng T6)

## Việc đã thực hiện

1. **Tổng hợp báo cáo gửi đội mô hình ([report/team/group_report.md](group_report.md)):**
   - Đối chiếu kết quả tái lập chỉ số v1/v2 từ P1 ([ket-qua/metrics_repro.md](../../ket-qua/metrics_repro.md)), cắt lát theo khoảng cách, class, mật độ LiDAR và thời gian ([ket-qua/slices.md](../../ket-qua/slices.md)), kết quả phân loại 40 episode từ P2 và P5, cùng `12/30` thao tác sửa nhãn `set_yaw` từ P3 ([ket-qua/fixes.csv](../../ket-qua/fixes.csv)).
   - Tính và kiểm chứng **Recall có trọng số theo class** (`Class 1–3` trọng số `1`; `Class 4–5` trọng số `2`): v1 đạt `83,5% (7231/8658)`, v2 tụt xuống `78,1% (6762/8658)` (`−5,4` điểm %, rộng hơn mức `−3,6` điểm % của recall thường), kèm báo cáo IDSW riêng (`49 → 94`).
   - Trình bày rõ **giới hạn suy luận** khi quy phần giảm recall từ mẫu 40 episode (mẫu ưu tiên lỗi cấu trúc, không đại diện ngẫu nhiên cho 1.009 episode) và minh bạch điểm lệch 1 mục ở phần `01–08` giữa P1 (`6 MDL, 1 LBL, 1 SNS`) và P2 (`7 MDL, 1 LBL`) để rà lại khi P5 hợp nhất nhánh.
2. **Xây dựng bảng quyết định ([ket-qua/decision.md](../../ket-qua/decision.md)):**
   - Đưa ra quyết định tách bạch theo từng đối tượng: **Rework** mô hình v2 (`Class 5` dải `10–40 m`, IDSW `49 → 94`, kích thước `Class 3`), **Rework** pipeline đồng bộ `sequence_03 (f22–30)`, **Rework cục bộ (`12 set_yaw`) / Hold (`649` hộp `0` điểm)** cho bộ nhãn, **Hold** 4 cụm mất điểm LiDAR (`seq03–05`) và **Release (duy trì baseline)** cho v1, kèm tiêu chí nghiệm thu định lượng.
3. **Chuẩn bị bộ 5 slide thuyết trình ([ket-qua/present.pdf](../../ket-qua/present.pdf)):**
   - Trình bày đúng 5 phần theo mục 10 của `docs/lab-day28.html`: (1) Giả thuyết & Phương pháp, (2) Số liệu tái lập v1 vs v2, (3) Phân tích lát cắt & chuỗi thời gian, (4) Kết quả phân loại 40 episode & Căn cứ sửa nhãn, (5) Quyết định & Điều kiện. Chỉ sử dụng số liệu tổng hợp và biểu đồ thống kê, không đưa ảnh BEV hay dữ liệu hộp VinFast.
4. **Phối hợp phần T4 (mục `25–32`, phản biện `33–37`):**
   - Số liệu phân loại 40/40 (`23 MDL, 9 SNS, 6 LBL, 2 PRC`) trong báo cáo tổng hợp được trích trực tiếp từ bản tổng hợp T4 của P2 (`2A202603149_NguyenCongQuy.md`) và đối chiếu với phân tích `33–40` của P5 (`3 MDL, 3 SNS, 2 PRC`). Cần P5/P2 đối chiếu thêm `ket-qua/triage.json` bản hợp nhất khi tích hợp vào `integration/day28-triage`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm chứng và cách kiểm:**
  - Tôi kiểm tra lại toàn bộ phép cộng tử số/mẫu số từng class từ `slices.md` bằng Python để đối chiếu với số tổng hợp trong `metrics_repro.md`: tổng 5 class đúng bằng `6.816` hộp nhãn, `5.683` TP (v1) và `5.438` TP (v2). Từ đó xác nhận `Recall có trọng số` cho v1 là `(3808+202+125)×1 + (1107+441)×2 = 7231 / 8658 = 83,52%` và cho v2 là `(3787+202+125)×1 + (1093+231)×2 = 6762 / 8658 = 78,10%`.
  - Tôi đối chiếu chéo số liệu trên các tệp của P1, P2, P3 và P5 (`fixes.csv` có đúng 12 thao tác `set_yaw` trên 12 track; `seq03 f22–30` chiếm `130/137` FP v1 và `126/144` FP v2; IDSW tăng `+45` gồm `+24` liền kề và `+21` qua gián đoạn) để đảm bảo không có sai số khi trích lên `group_report.md`, `decision.md` và `present.pdf`.
  - **Cách kiểm khi dùng công cụ AI:** Chỉ sử dụng AI trên các số liệu tổng hợp từ các nhánh Markdown/CSV trong repo (tuyệt đối không đưa `student_pack/`, ảnh chụp BEV hay dữ liệu hộp VinFast); mọi phép tính phần trăm, tỷ lệ và bố cục 5 trang `present.pdf` đều được kiểm tra lại bằng script Python cục bộ và mở xem trực tiếp từng trang.
- **Điều đã học:** Khi bảo vệ quyết định **Rework** trước đội mô hình, chỉ số tổng hợp (`−3,6` điểm % Recall) dễ bị tranh cãi hoặc đổ lỗi cho nhãn; nhưng khi ghép **cắt lát chéo (`Class 5 × 10–40 m`: mất `210/245` TP)**, **Recall có trọng số (`−5,4` điểm %)** và **tách riêng lỗi quy trình (`seq03 f22–30` dịch `P[f+1]` bật khớp từ `8,5%` lên `92,4%`)**, bức tranh trách nhiệm trở nên rành mạch và có điều kiện kiểm chứng cụ thể cho từng bên.

## Exit ticket (3 câu cá nhân)

1. **Phép đo phân biệt `LBL` và `MDL` khi cả hai cùng cho ra một episode `miss`, và vì sao:** Kiểm tra đồng thời số điểm LiDAR trong hộp nhãn (`n_points` từ `support.csv`), độ ổn định kích thước/quỹ đạo nhãn qua các frame lân cận và trạng thái khớp của bản `v1` trên cùng hộp. Nếu hộp có đủ điểm (`≥ 8` điểm), kích thước ổn định và `v1` bắt được (`v1 TP → v2 FN`, như `243/245` hộp v2 mất thêm), đó là lỗi mô hình (`MDL`); ngược lại, nếu hộp `0` điểm đơn lẻ (không nằm trong cung góc mất tia diện rộng) hoặc nhảy tâm/kích thước bất thường khiến cả hai bản cùng bỏ sót, đó nghiêng về lỗi nhãn (`LBL`).
2. **Vì sao dùng episode thay cho từng frame lỗi làm đơn vị phân tích, kèm ví dụ:** Một lỗi gốc (như lệch đồng bộ hay kéo sai kích thước một xe) lặp lại trên nhiều frame liên tiếp; đếm theo frame sẽ thổi phồng giả tạo mức độ nghiêm trọng của lỗi kéo dài. Ví dụ trong dữ liệu nhóm: sự cố lệch 1 frame tại `sequence_03 f22–30` tạo ra hơn trăm frame/hộp `miss` và `126–130` FP, nhưng thực chất bắt nguồn từ một sự cố quy trình (`PRC`) duy nhất ngay sau khoảng đứt `f21`.
3. **Một kết luận của nhóm chưa chắc chắn và phép đo làm nó chắc chắn hơn:** Trong `649` hộp nhãn `0` điểm LiDAR (`603` hộp bị cả v1 và v2 bỏ sót), hiện chưa tách được chính xác bao nhiêu phần là che khuất cảm biến (`SNS`) và bao nhiêu phần là nhãn ma (`LBL`), đồng thời mẫu 40 episode ưu tiên lỗi cấu trúc chưa cho phép suy trực tiếp tỷ trọng giảm recall chung. Để chắc chắn hơn, cần đối chiếu từng hộp `0` điểm với mật độ điểm nền theo cung góc ở cùng frame (và ảnh camera nếu được phép) kết hợp lấy mẫu ngẫu nhiên không phân tầng trên các hộp `v1 TP → v2 FN`.
