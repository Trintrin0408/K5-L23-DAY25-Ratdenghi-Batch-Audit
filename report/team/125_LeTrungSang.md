# Phiếu cá nhân · Day 25 – P2

- Nhóm: 01 – Ratdenghi
- Mã vai: P2
- Họ tên: Lê Trung Sang
- MSSV: 2A202603125
- Phụ trách: script `src/batch_checks.py` (và `scripts/fix_lot.py`); máy giữ task lo3. Vòng 1 đọc lo3, vòng 2 sửa lo1 + lo2, vòng 3 xác minh lo6.

## Nhật ký nhận định cá nhân trước T7

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 – Frame đo mốc đối chiếu | s01f03: pre-label tiết kiệm 62,2% so với vẽ tay (18 box), 67,5% so với Day 24 v1 (20 box) | pp cao ở Car gần ego, thấp ở Cyclist/Pedestrian xa; công sửa bản sửa so Day 24 v1 là 8,6 | Đã chạy đủ 3 lệnh `cost`, gửi Mai cùng `ket-qua/prelabel_report.md` |
| Vòng 1 – lo3 | Nghi cả lô ở đáy Pedestrian (L-Z) và kích thước Car (L-SIZE); 25,7% box lệch đáy (E2) | L-Z: median base Ped −1,73 vs tham chiếu −1,46; L-SIZE trong Bảng 4.3: Car 0,61, Ped 0,71, Cyclist 0,97; E2 47/183, E6 4, E3 2 | Gửi Tiến 5 box: s03f45 p14 (Ped), s03f14 p10 (Car), s01f33 p15 (Car), s03f45 p6 và s05f24 p31 (E6) |
| Vòng 2 – lo1, lo2 | KHÔNG lỗi đáy cả lô khi đo `ground_z` thật từ PCD; chỉ lỗi rải rác từng box | lo1 base−ground median: Car +0,07 / Cyclist +0,21 / Ped +0,13 (<0,3); E2 90, E3 2, E6 19. lo2: Car +0,08 / Truck −0,08 / Cyclist +0,12 / Ped +0,15; E2 15, E3 12, E6 4 | Sửa: lo1 drop 3 ghost + hạ 2; lo2 scale 3 + hạ 1. Không áp `--dz −0,38` vì `REF_BASE` đã bị `ground_z` bác bỏ |
| Vòng 3 – lo6 | Sau sửa dz ≈ −0,5 của Mai, lô đã sát đất ở Car/Cyclist | median base−ground: Car +0,518 → +0,018; Cyclist +0,554 → +0,054; Pedestrian còn +0,373 (5 mẫu) | Xác minh 2 box khác ticket: s01f56 p11 (+0,476 → −0,024), s03f57 p12 (+0,599 → +0,099); ghi 2 lượt `opened=Y` |
| Một cảnh báo của script mà tôi cho là nhầm | `batch_rule_base` báo L-Z cho lo1/lo2 là nhầm | `REF_BASE` là proxy toàn cục (−1,74/−1,56/−1,46), không phải mặt đất thật; đo `ground_z` từ PCD cho median lệch < 0,3 m | Không sửa đáy cả lô theo proxy; chỉ sửa box có `ground_z` thật lệch |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | lo3 s03f45 p23 tưởng là Pedestrian hợp lệ | dài 1,509 m vượt bảng Pedestrian (0,3–0,9), khớp Cyclist | Đổi nhãn sang Cyclist, length 1,6 trong `lo3_fixed.json` |

## Đối chiếu sau T7

Một điều tôi đổi hoặc vẫn còn phân vân:

Chưa có đáp án từ Coach tại thời điểm viết. Điểm còn phân vân: ngưỡng L-Z 0,3 m áp cho cả class mỏng (Pedestrian 5–9 box) dễ báo nhầm, nên cần kèm số mẫu `n` khi kết luận.

## Exit ticket

### Câu 1

Lỗi cả lô khác lỗi một box thế nào? Nêu một mã L-* và một số đo đủ để người khác xác minh kết luận.

Lỗi cả lô là sai hệ thống lặp trên phần lớn box của lô (cùng một kiểu, cùng một chiều), còn lỗi một box chỉ là cá biệt. Ví dụ **L-Z** ở lo6 trước sửa: Car có 128 box, median base −1,23 m so với tham chiếu −1,74 m, lệch **+0,51 m** — toàn bộ class Car bị nâng, không phải vài box. Ngược lại, E2 ở lo3 chỉ là box lẻ như `s03f45 p13` lệch **+1,06 m**. Số đo để người khác xác minh: **median base theo class + số mẫu n + ground offset** (Car lo6: n=117, offset +0,518 m).

### Câu 2

Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

Với lo6 sau phép dịch dz ≈ −0,5: median ground offset Car **+0,518 → +0,018 m**, Cyclist **+0,554 → +0,054 m** (đo `ground_z` từ PCD), nên **giữ** phép sửa. Xác minh trên 2 box khác các box đã dùng để chỉnh: `s01f56 p11` Car +0,476 → **−0,024 m**, `s03f57 p12` Car +0,599 → **+0,099 m**. Lưu ý Pedestrian còn +0,373 m (5 mẫu) nên chưa kết luận cho class này.

### Câu 3

Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

Chọn **Hold**. Kiểm tra toàn bộ 7 box hợp lệ, ghi `qc_shortfall` trong `ket-qua/diagnosis.json` (ví dụ: "Còn 7 box trong bán kính 50 m sau sửa"), ghi số lượng QC thực tế và lý do trong `ket-qua/decision.md`, giữ Hold đến khi nộp.
