# Pre-label có tiết kiệm công không · Nhóm Ratdenghi

Frame Day 24 đã đo: `s01f03` · bản CSV sau khi sửa: `local/t1_final.csv` · lệnh: `python scripts/prelabel.py cost …`

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa | 11 | 7 | 11 | 0 | 6,8 |
| pre-label → Day 24 v1 | 14 | 5 | 10 | 1 | 6,5 |
| bản bạn sửa → Day 24 v1 | 8 | 8 | 2 | 4 | 8,6 |

Vẽ mới toàn bộ tốn 1 × số box. Sửa pre-label tiết kiệm được: 62,2% so với vẽ tay 18 box (bản sửa), và 67,5% so với vẽ tay 20 box (Day 24 v1). Sau khi sửa, bản của nhóm vẫn còn lệch Day 24 v1 (công sửa 8,6 · 57,0%) — chủ yếu do sửa lại hình học và thêm 4 box bị bỏ sót.

Một lỗi `checks.py` bắt được: `p21` (Car, score 0,40) bị gắn `E6/R_GHOST` — box không có điểm LiDAR bên trong · Một lỗi nó bỏ sót: `p29` (Cyclist, score 0,22) không bị gắn cờ dù điểm thấp và xa, thực tế cần xoá theo Day 24 v1.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| s01f03 | p1 | Car | 0,95 | Gần ego, nhiều điểm, kích thước đúng Bảng 4.3, khớp Day 24 v1 |
| s01f03 | p3 | Car | 0,93 | Khoảng cách trung bình, điểm dày, không bị cờ E |
| s01f03 | p5 | Car | 0,90 | Score cao, hình học chuẩn, không cảnh báo |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| s01f03 | p28 | Pedestrian | 0,24 | Score rất thấp, xa, bị cờ `E2/R_DAY` (nghi sai/ma) |
| s01f03 | p29 | Cyclist | 0,22 | Score thấp nhất, xa ego, thực tế phải xoá theo Day 24 v1 |
| s01f03 | p21 | Car | 0,40 | Bị cờ `E6/R_GHOST` — không có điểm LiDAR trong box |

Tôi tin model ở Car gần ego (< 15 m) có score ≥ 0,85 và điểm dày, vì các box này khớp gần như hoàn toàn với nhãn Day 24 v1.
