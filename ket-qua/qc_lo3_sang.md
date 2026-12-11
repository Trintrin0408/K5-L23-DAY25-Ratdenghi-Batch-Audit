# QC lo3 (Sang) — kiểm thủ công trên số liệu/PCD

Mẫu 10 box ngẫu nhiên (seed `lo3`) + 4 box E6 nặng. `n` = số điểm LiDAR trong box, `off` = base − ground_z (m).

| frame | box_id | class | n điểm | off (m) | size bảng 4.3 | kết luận | mức | ghi chú |
|---|---|---|---:|---:|---|---|---|---|
| s01f33 | p19 | Car | 23 | -0.07 | OK | OK |  | sát mặt đất, kích thước chuẩn |
| s03f14 | p7 | Cyclist | 35 | +0.42 | OK | E2 | nhẹ | đáy cao hơn mặt đất ~0.42 m |
| s03f45 | p4 | Cyclist | 70 | +0.63 | OK | E2 | chính | đáy cao hơn mặt đất 0.63 m, cần hạ z |
| s03f45 | p13 | Car | 105 | +1.06 | OK | E2 | nặng | đáy nổi hẳn 1.06 m dù nhiều điểm |
| s03f45 | p15 | Car | 1091 | +0.16 | OK | OK |  | điểm dày, sát đất |
| s03f45 | p19 | Car | 17 | N/A | OK | OK |  | ground ring thưa, nhưng box hợp lý |
| s04f59 | p6 | Car | 24 | +0.15 | OK | OK |  | sát đất |
| s05f12 | p4 | Cyclist | 67 | +0.04 | OK | OK |  | sát đất |
| s05f12 | p18 | Car | 464 | +0.08 | OK | OK |  | điểm dày, sát đất |
| s05f24 | p16 | Car | 34 | +0.15 | OK | OK |  | sát đất |
| s03f45 | p6 | Car | 2 | N/A | OK | E6 | nặng | gần như rỗng (2 điểm) — nghi ghost |
| s03f45 | p18 | Car | 3 | +0.71 | OK | E6/E2 | nặng | rất ít điểm (3), đáy lệch 0.71 m |
| s05f24 | p31 | Car | 3 | N/A | OK | E6 | nặng | rất ít điểm (3) — nghi ghost/xa |
| s05f24 | p17 | Car | 1 | +0.87 | OK | E6/E2 | nặng | 1 điểm, đáy lệch 0.87 m — ghost |

## Đã sửa trong `lo3_fixed.json`
- Drop 4 box ghost E6: `s03f45:p6`, `s03f45:p18`, `s05f24:p17`, `s05f24:p31`.
- Hạ đáy E2: `s03f45:p13` (−1.060), `s03f45:p4` (−0.627), `s03f14:p7` (−0.416).
- E3 kích thước: `s03f14:p10` Car, length 3.063 → 3.8.
- E3 + mislabel: `s03f45:p23` Pedestrian (dài 1.509) → Cyclist, length 1.6.

## Còn lại (không sửa)
- 47 cờ E2 `rule_base` là false positive L-Z do `REF_BASE` toàn cục, không phải lỗi từng box.

Tóm tắt mẫu: 7 OK / 7 lỗi (4 nặng E6/E2 ghost/đáy nổi, 1 nặng E2, 1 chính E2, 1 nhẹ E2). Lỗi nổi bật là **E6 (box rỗng/ghost)** và **E2 đáy nổi** rải rác; Car gần ego tốt.
