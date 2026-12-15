# Tái lập số liệu — Nhóm ABCDE

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
```

Các lệnh kiểm thử độ nhạy giao thức chạy thêm:

```
python -m evalkit --metrics all --v1 --iou 0.5
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --v1 --iou 0.7
python -m evalkit --metrics all --iou 0.7
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% (0,8338) | 83,4% (83,38%) | 0,0 điểm % | 5683 / 6816 | Khớp tuyệt đối theo giao thức BEV IoU ≥ 0,3, tham lam, không xét class, cộng gộp 5 sequence |
| Recall | v2 | 79,8% (0,7978) | 79,8% (79,78%) | 0,0 điểm % | 5438 / 6816 | Khớp tuyệt đối; v2 mất đúng 245 TP so với v1 (−3,6 điểm %, không cứu thêm hộp nào) |
| Precision | v1 | 96,8% (0,9683) | 96,8% (96,83%) | 0,0 điểm % | 5683 / 5869 | Khớp tuyệt đối (186 FP trên 5 sequence) |
| Precision | v2 | 95,9% (0,9586) | 95,9% (95,86%) | 0,0 điểm % | 5438 / 5673 | Khớp tuyệt đối (235 FP; chênh v2 − v1 là −0,97 điểm %, thẻ báo cáo làm tròn −1,0 điểm %) |
| IDSW | v1 | 49 | 49 | 0 | 49 sự kiện (trên toàn bộ track nhãn, so lần khớp gần nhất trước đó) | Khớp tuyệt đối; nếu chỉ đếm trên frame liền kề (`--consecutive-idsw`) còn 27 |
| IDSW | v2 | 94 | 94 | 0 | 94 sự kiện (tăng +45 so với v1, gần gấp đôi) | Khớp tuyệt đối; nếu chỉ đếm trên frame liền kề (`--consecutive-idsw`) còn 51 (vẫn gần gấp đôi 27) |
| Frag | v1 | 207 | 207 | 0 | 207 đoạn đứt (tổng `số đoạn khớp liên tiếp − 1` trên mỗi track nhãn) | Khớp tuyệt đối |
| Frag | v2 | 225 | 225 | 0 | 225 đoạn đứt (tăng +18 so với v1) | Khớp tuyệt đối |

Recall = TP / số hộp nhãn (`6816`). Precision = TP / số hộp dự đoán (`5869` với v1, `5673` với v2). IDSW đếm số lần pred ID của lần khớp hiện tại khác pred ID của lần khớp gần nhất trước đó trên cùng một track nhãn. Frag cộng `(số đoạn khớp liên tiếp − 1)` trên từng track nhãn có ít nhất một lần khớp.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |
| **Gộp (micro)** | **6816** | **5869** | **5683** | **83,4% (5683/6816)** | **96,8% (5683/5869)** | **49** | **207** |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |
| **Gộp (micro)** | **6816** | **5673** | **5438** | **79,8% (5438/6816)** | **95,9% (5438/5673)** | **94** | **225** |

## Kiểm thử độ nhạy giao thức

| Phép thử | Recall v1 (TP/GT) | Recall v2 (TP/GT) | Δ Recall (v2 − v1) | Precision v1 → v2 | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- | ---: | --- | --- | --- |
| Mặc định (`--iou 0.3`, không xét class) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | 96,8% → 95,9% | 49 → 94 (+45) | 207 → 225 (+18) |
| Siết ngưỡng `--iou 0.5` | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 điểm % | 95,4% → 94,5% | 48 → 92 (+44) | 221 → 233 (+12) |
| Siết mạnh `--iou 0.7` | 70,3% (4792/6816) | 66,2% (4509/6816) | −4,2 điểm % | 81,6% → 79,5% | 47 → 87 (+40) | 345 → 329 (−16) |
| Đếm IDSW liền kề (`--consecutive-idsw`) | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm % | 96,8% → 95,9% | 27 → 51 (+24) | 207 → 225 (+18) |
| Xét đúng class trên cặp đã khớp (`IoU ≥ 0,3`) | 82,8% (5642/6816) | 78,6% (5357/6816) | −4,2 điểm % | 96,1% → 94,4% | — | — |
| Trung bình đơn 5 sequence (macro) | 83,3% | 79,7% | −3,6 điểm % | 96,5% → 95,5% | — | — |

## Giao thức đã kiểm

- Ngưỡng IoU: **BEV IoU ≥ 0,3** (không xét z và chiều cao h).
- Cách khớp: **Tham lam (greedy) theo IoU giảm dần** trên từng frame; hòa ưu tiên chỉ số dòng nhỏ hơn.
- Có xét class không: **Không (class-agnostic)** trong báo cáo công bố. Khi kiểm thêm tỷ lệ khớp đúng class trên các cặp đã khớp, v1 đạt `5642/5683` (`99,3%`, 41 hộp lệch class) còn v2 giảm xuống `5357/5438` (`98,5%`, 81 hộp lệch class — gấp đôi v1), khiến recall xét class giảm sâu hơn (`−4,2` điểm %).
- Cách gộp sequence: **Micro-pooling** (cộng tử số và mẫu số cả 5 sequence rồi mới chia). Nếu tính trung bình đơn (macro) thì lệch nhẹ `0,04–0,09` điểm % (`83,34% → 79,69%`), không đổi kết luận.
- Giải thích chênh lệch và nhận xét quan trọng về độ nhạy:
  1. **Không có chênh lệch đo đạc với `model_report.json`:** cả 4 chỉ số gộp và toàn bộ bảng từng sequence đều khớp 100% tới từng hộp và sự kiện. Lưu ý duy nhất là phần `−1,0` điểm % Precision trên thẻ tóm tắt là kết quả làm tròn của `95,86% − 96,83% = −0,97` điểm %.
  2. **Kết luận v2 suy giảm KHÔNG phải do chọn ngưỡng IoU:** siết lên `0,5` hay `0,7` thì mức tụt recall của v2 vẫn giữ nguyên hoặc rộng hơn (`−3,5` đến `−4,2` điểm %) và IDSW vẫn tăng gần gấp đôi (`+40` đến `+45`).
  3. **Đối chiếu trực tiếp hộp theo hộp giữa v1 và v2:** trong `6816` hộp nhãn, v2 làm mất `245` hộp mà v1 bắt được (`v1 TP → v2 FN`) và **không bắt thêm được bất kỳ hộp nào (`0` hộp `v1 FN → v2 TP`)**. Vì dùng chung một bộ nhãn, mức tụt thuần `−245` TP và `+45` IDSW (`+24` ngay trên các cặp frame liền kề) không thể đổ hoàn toàn cho nhãn.
  4. **Dấu hiệu bất thường ở `sequence_03` và xe lớn (`Class 3`):** `sequence_03` có Precision thấp bất thường ở cả hai bản (`86,4%` với `137` FP ở v1; `85,1%` với `144` FP ở v2) so với 4 sequence còn lại (`97,5%–100,0%`), cần cắt lát theo thời gian ở T3. Đồng thời, trái với tuyên bố *"ổn định hơn ở xe lớn"* trong `model_report.json`, trên các cặp `Class 3` cùng khớp cả hai bản (`125` hộp), chiều dài trung vị của v2 bị co ngắn còn `6,26–7,73 m` so với `9,98–12,50 m` của nhãn và `10,10–12,47 m` của v1.
