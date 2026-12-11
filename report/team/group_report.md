# Báo cáo nhóm · Day 25

- **Mã nhóm:** 01 · **Lớp/level:** L2 · **Repo:** `K5-L23-DAY25-Ratdenghi-Batch-Audit`
- **Phân công:** xem [TEAM.md](../../TEAM.md). P1 Mai (lo1, lo2), P2 Sang (lo3), P3 Tiến (lo4, nhật ký), P4 Trân (lo5, QC), P5 Trinh (lo6, giờ, tệp, slide, máy chung)
- **Khóa bài:** tag `lock-d25` (commit `fc6dd59`)

## Bảng 6 batch

| Lô | Chẩn đoán ban đầu (script) | Sau khi mở box | Phép sửa giữ lại | QC (chinh / nang) | Quyết định | Nguyên nhân gốc |
| --- | --- | --- | --- | --- | --- | --- |
| lo1 | Không cờ L-XY; cờ L-Z, L-SIZE | **L-XY** cả lô: mọi box lệch (+0,40; −0,35) m so với cụm điểm | `dx −0,40, dy +0,35` cả 217 box; điểm trong box 30 409 → 45 596 (+50%) | 3/11 (E2 lẻ, 27%) / 0 | Release | cảm biến |
| lo2 | Cờ L-XY (Car dx +0,46 m) | **L-NONE**: cờ L-XY là nhầm, lệch tâm do LiDAR chỉ quét mặt gần; dịch thử không tăng điểm | 4 box E3 lẻ | 3/9 (E2, E3, E4 khác mã) / 1 (box ma tại xe thu, TK-3) | Release | – |
| lo3 | Cờ L-Z, nghi L-YAW | **L-NONE**: thử xoay Cyclist 180° rồi hoàn tác vì bản gốc đúng chiều | 9 box lẻ (4 box ma, 3 E2, 2 E3) | 0/13 / 0 | Release | – |
| lo4 | Cờ L-SIZE, L-Z (Cyclist) | **L-SIZE** trên Car: 0% trong Bảng 4.3, co ~0,86 lần; L-Z Cyclist là nhầm (+0,21 m) | Car `l×1,15 w×1,16 h×1,17`, giữ đáy; E3 49 → 2 | 0/8 / 0 | Release | quy trình |
| lo5 | Cờ L-Z, L-SIZE | **L-NONE**: L-Z chỉ do Pedestrian n = 10; 3 lỗi lẻ (2 box ma, 1 Pedestrian lơ lửng) | Giữ pre-label gốc | 2/8 (E2 ngược chiều nhau) / 0 | Release | – |
| lo6 | Cờ L-Z | **L-Z** cả lô: đáy Car +0,52 m so với mặt đất | `dz −0,5`; E2 135 → 76, đáy Car +0,02 m | 1/11 (E2 lẻ) / 0 | Release | cảm biến |

Ngân sách mở box: **38/40** lượt ([audit_log.csv](../../ket-qua/audit_log.csv)). 2 lượt để dành xác minh lo1 nhưng chưa dùng trước khi khóa bài; phép sửa lo1 được kiểm bằng số điểm LiDAR trong box trên toàn lô.

## Dẫn chứng

| Chặng | Tệp |
| --- | --- |
| T1 | [prelabel_report.md](../../ket-qua/prelabel_report.md) |
| T2 | [audit_plan.md](../../ket-qua/audit_plan.md) |
| T3 | [batch_report.json](../../ket-qua/batch_report.json), [script_note.md](../../ket-qua/script_note.md), [flags.csv](../../ket-qua/flags.csv) |
| T4 | [audit_log.csv](../../ket-qua/audit_log.csv), [fix_log.csv](../../ket-qua/fix_log.csv), [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json), `lo1/2/3/4/6_fixed.json` |
| T5 | [model_defect_report.md](../../ket-qua/model_defect_report.md), [TK-1](../../ket-qua/tickets/TK-1.md) (L-Z lo6), [TK-2](../../ket-qua/tickets/TK-2.md) (L-SIZE lo4), [TK-3](../../ket-qua/tickets/TK-3.md) (box ma tại xe thu, cả 6 lô) |
| T6 | [qc.csv](../../ket-qua/qc.csv) (60 box, seed `01`), [decision.md](../../ket-qua/decision.md), [diagnosis.json](../../ket-qua/diagnosis.json) |
| T7–T8 | [present.pdf](../../ket-qua/present.pdf) |

## Script: đúng, nhầm, bỏ sót

- **Đúng:** L-Z lo6 (+0,52 m, 70% box cờ E2), L-SIZE lo4 (0% so với 51–69% ở lô khác).
- **Nhầm:** L-SIZE ở cả 6 lô (ngưỡng 80% cao hơn mọi lô sạch); L-XY lo2 (lệch tâm đổi dấu theo phía trái/phải xe thu); L-Z so với `REF_BASE` toàn cục ở lo1, lo3, lo4 thay vì mặt đất quanh box.
- **Bỏ sót:** L-XY lo1 (trung vị lệch nhỏ, chỉ lộ ra khi dịch thử và đếm điểm); box ma đè lên xe thu ở cả 6 lô (200–650 điểm bên trong, nên rule E6 "không có điểm" không bắt được).

## Kết luận sau phản biện và điều nhóm bỏ sót

- **Giữ quyết định:** cả 6 lô Release. Ba lô có lỗi cả lô (lo1, lo4, lo6) đã sửa và đo lại; QC 60 box không có mã lỗi nào lặp quá 30% ở một lô.
- **Điều nhóm bỏ sót:** lo1 lệch vị trí cả lô (L-XY) mà script không bật cờ. Nhóm chỉ phát hiện ở vòng 3 khi dịch thử, nên phải sửa thêm, rút lại mẫu QC và không còn lượt mở box để xác minh bằng mắt.
- **Bài học:** số liệu cả lô chỉ đáng tin khi so với 5 lô còn lại; một ngưỡng cố định báo cả 6 lô, còn lỗi lo1 chỉ lộ ra khi đo xem phép sửa có làm box ôm thêm điểm không.
- **Sau T7:** _cập nhật nếu đáp án của Coach khác chẩn đoán trên; nếu đổi quyết định thì thêm `ket-qua/verdict_revised.json`._
