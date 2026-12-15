# Day 28 · Phân công nhóm ABCDE

**Lead** @QuVinh123 · **Mã nhóm đề xuất** `ABCDE` (theo tên repo). P5 xác nhận mã với cả nhóm trước phút 10. Nếu nhóm đã tạo mẫu, giữ nguyên mã đã dùng.

## Người phụ trách và hạn bàn giao

Các mốc tính từ lúc bắt đầu lab. Tệp kết quả nằm trong `ket-qua/` trừ khi ghi đường dẫn khác.

| Vai trò | GitHub | Việc cần bàn giao |
| --- | --- | --- |
| P1 · Đánh giá | @NEITP | **Phút 30** — Chạy `evalkit` cho v1 và v2, ghi số gộp và từng sequence vào `metrics_repro.md`. **Phút 45** — Gửi P4 `slices.md` với ít nhất 4 lát, mỗi ô có tử số và mẫu số. |
| P2 · Phân loại | @nguyencongquy | **Phút 45** — Chạy `python -m evalkit --sample MA_NHOM` (thay `MA_NHOM` bằng mã đã chốt) để tạo `sample40.json` và đối chiếu với giao diện. **Phút 90** — Hợp nhất `triage.json`, xử lý mục trùng, kiểm 40/40 mục có bằng chứng bằng số và gửi cả hai tệp qua kênh nội bộ của coach. |
| P3 · Sửa nhãn | @phungdanhkhoa | **Trước phút 110** — Nhận kết quả từ P2, kiểm bằng chứng LiDAR cho từng thao tác trong `fixes.csv` (tối đa 30). Rà lại ID sau khi tách/gộp track, xử lý hết lỗi và giao P5 bản cuối. |
| P4 · Báo cáo | @phonghoang30082004 | **Trước phút 135** — Tổng hợp số liệu từ P1–P3 vào `report/team/group_report.md`, ghi quyết định cho v2 và bộ nhãn kèm căn cứ trong `decision.md`. Hoàn thiện `present.pdf` gồm 5 slide và điều phối phần trình bày. |
| P5 · Lead và điều phối | @QuVinh123 | **Phút 10** — Chốt vai, mã nhóm và kiểm tra thiết lập. Xác nhận nơi nộp và quyền đọc của coach. **Phút 110** — Kiểm và nộp bản sửa một lần với tag `fixes-d28`. **Phút 135** — Kiểm hồ sơ nhóm và 5 báo cáo cá nhân, đẩy nhánh nộp và tag `nop-d28`. |

## T4 · Chia 40 episode và phản biện chéo

Dùng **vị trí từ 1 đến 40** trong danh sách `sample` của `sample40.json` do P2 chốt. Giữ nguyên thứ tự khi tra ID. Mỗi người xử lý 8 mục rồi kiểm tra ít nhất 5 mục của người khác.

| Người | Phân loại | Phản biện |
| --- | --- | --- |
| P1 | 01–08 | 09–13 của P2 |
| P2 | 09–16 | 17–21 của P3 |
| P3 | 17–24 | 25–29 của P4 |
| P4 | 25–32 | 33–37 của P5 |
| P5 | 33–40 | 01–05 của P1 |

- **Phút 75** — Xuất phần đã làm, chuyển cho người phản biện qua kênh nội bộ. Mỗi nguyên nhân phải có ít nhất một con số trong `evidence`.
- **Phút 85** — Thống nhất các mục còn tranh luận và gửi P2 bản đã rà. Nếu còn hai giả thuyết, ghi cả hai và phép đo để phân biệt.

## Việc chung

- Trước phút 135, mỗi người hoàn thành [báo cáo cá nhân](templates/individual_report.md) tại `report/team/<MSSV>_<HoTen>.md` trong repo nộp được cấp quyền.
- Phút 135–175, cùng trình bày và trả lời câu hỏi. Phút 175–180, từng người gửi [exit ticket](templates/exit_ticket.md) qua kênh coach chỉ định.
- Bản phân công công khai chỉ dùng tài khoản GitHub. Bổ sung họ tên và MSSV trong bản nộp riêng theo [quy định](RULES.md). Giữ dữ liệu từng episode và track trong kênh nội bộ được duyệt. Không đưa gói dữ liệu hoặc ảnh chụp vào Git.

[Xem các mốc kiểm tra](CHECKPOINTS.md) · [Danh sách tệp và cách nộp](SUBMISSION.md)
