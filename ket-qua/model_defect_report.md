# Báo cáo lỗi model · Nhóm 01 – Ratdenghi

Người lập: P3 · Tham chiếu: `ket-qua/batch_report.json`, `ket-qua/flags.csv`, `ket-qua/T5_bang_so.md`, `ket-qua/prelabel_report.md`, `ket-qua/audit_log.csv`, `ket-qua/fix_log.csv`, `ket-qua/tickets/TK-3.md` (tổng 1.060 box gốc trong bán kính ngang 50 m trên 1.092 box gốc, 6 lô, 36 frame).

## 1. Tóm tắt

Qua đối chiếu `src/batch_checks.py` (`batch_report.json`, `flags.csv`) và kiểm định LiDAR/CVAT đến thời điểm hiện tại, nhóm ghi nhận **3 lô có lỗi cả lô (`lo1`, `lo4`, `lo6`)** và **3 lô sạch (`lo2`, `lo3`, `lo5`)** kèm các lỗi rải rác của model lặp lại trên mọi lô:

- **`lo1` (`L-XY` toàn lô, tất cả class):** Mọi box bị dịch có hệ thống khoảng `(+0,40; −0,35) m` trên mặt bằng (median lệch tâm `dx=+0,188 m`, `dy=−0,175 m`; 18 `E6`). Thử nghiệm dịch ngược `dx=−0,40, dy=+0,35` tăng tổng điểm LiDAR bên trong box từ `30.406` lên `45.767` (`+50,5%`), giảm `E6` từ `18 → 5`. Nhóm đã áp phép dịch `dx=−0,40, dy=+0,35` lên `ket-qua/lo1_fixed.json` (sau 5 box P2 đã sửa lẻ: xoá 3 `E6`, hạ `dz` 2 `E2`), ghi một dòng `fix_log.csv`, chạy lại `batch_report_sau_sua.json` và rút lại mẫu QC.
- **`lo2` (`L-NONE`, lô đối chứng sạch):** Trung vị kích thước `Car` chuẩn (`4,39 × 1,83 × 1,56 m`), lệch đáy theo `ground_z` chỉ `+0,079 m`, phép tìm dịch tối ưu cho `(0,0; 0,0)` (`+0,0%` điểm). Cảnh báo `L-XY` trên `Car` (`median_dx=+0,461 m`) là cảnh báo nhầm do LiDAR chỉ quét mặt gần xe (`x > 5 m: med_dx=+1,500 m` vs `x < −5 m: med_dx=−1,042 m`). P2 đã sửa 4 box lỗi lẻ `E3` trong `ket-qua/lo2_fixed.json`.
- **`lo3` (`L-NONE`, đã bác bỏ nghi ngờ `L-YAW` và `L-Z` sau kiểm tra CVAT):** Dù thống kê cặp song song `< 8 m` gợi ý `7/10 (70,0%)` `Cyclist` ngược hướng `Car`, khi P3 thử xoay `+180°` và kiểm tra trực tiếp bằng mắt trong CVAT (`D25-01-lo3-fixed`): `#49` (`s03f14:p17`) và `#60` (`s03f45:p3`) bị quay thành **sai chiều** (chứng tỏ bản gốc vốn đúng chiều), `#91` (`s03f45:p34`) chỉ là lỗi lẻ `E1`, còn `#3` (`s01f33:p3`), `#67` (`s03f45:p10`) và `#71` (`s03f45:p14`) là box ma `E6`. Nhóm đã **hoàn tác** bản thử xoay của P3 ra khỏi `ket-qua/`; bản cuối của `lo3` là `lo3_fixed.json` của P2, chỉ sửa lỗi lẻ (xoá 4 box ma, hạ đáy 3 box, sửa 2 box `E3`), không xoay hướng (`L-NONE`). Cảnh báo `L-Z` trên `Pedestrian` (`n=7`) cũng là cảnh báo nhầm (`median_ground_offset=+0,005 m`).
- **`lo4` (`L-SIZE` trên `Car`, đã xác nhận bằng mắt trên CVAT & đã sửa):** Toàn bộ `135` box `Car` bị co kích thước xuống trung vị `3,54 × 1,49 × 1,27 m` (tỉ lệ trong Bảng 4.3 là `0/135 = 0,0%`, `48` box `E3`), nhỏ hơn khoảng `14–15%` so với chuẩn các lô sạch (`~4,04 × 1,73 × 1,50 m`). Kiểm tra trực tiếp trên `D25-01-lo4` thấy `#74` (`s03f52:p14`) và `#130` (`s04f27:p1`) đúng chiều nhưng cuboid co nhỏ ôm sát vào thân xe (`E3`), còn `#26` (`s02f06:p26`) và `#66` (`s03f52:p6`) là box ma `E6`. Đã sửa bằng `scripts/fix_lot.py --class Car --scale-l 1.15 --scale-w 1.16 --scale-h 1.17 --keep-base` thành `ket-qua/lo4_fixed.json` (trung vị `4,07 × 1,72 × 1,49 m`, `E3` giảm `48 → 1`, đạt Bảng 4.3 `0% → 53,3%`). Cảnh báo `L-Z` trên `Cyclist` (`median_base=−1,139 m`) chỉ lệch `+0,213 m` so với `ground_z` (`< 0,3 m`) nên không phải lỗi độ cao cả lô.
- **`lo5` (`L-NONE`, lô sạch):** `Car` (`4,12 × 1,74 × 1,50 m`, `gz_off=+0,143 m`) và `Cyclist` (`1,89 × 0,70 × 1,76 m`, `gz_off=+0,026 m`) đều đạt ngưỡng. Cảnh báo `L-Z` ở `Pedestrian` (`gz_off=+0,494 m`) chỉ rơi trên `n=10` box lẻ ở khu vực vỉa hè/dốc (`diff` dao động từ `−0,45 m` đến `+1,06 m`).
- **`lo6` (`L-Z` toàn lô, tất cả class, đã sửa):** Đáy box bị nâng cao khoảng `+0,52 m` so với `ground_z` (`Car +0,518 m`, `Cyclist +0,555 m`, `Pedestrian +0,873 m`), gây `135/192 (70,3%)` box dính cờ `E2`. Đã sửa bằng `dz = −0,5 m` thành `ket-qua/lo6_fixed.json` (giảm cờ `E2` từ `135 → 76`).
- **Lỗi lặp của model trên mọi lô:** Ghi nhận `29` box ma (`E6`, chi tiết trong `ket-qua/tickets/TK-3.md`) có tâm nằm trong bán kính `< 1,5 m` quanh gốc LiDAR (đè lên chính xe thu dữ liệu: `lo1: 5, lo2: 1, lo3: 6, lo4: 5, lo5: 5, lo6: 7`).

## 2. Lỗi theo class × khoảng cách × batch

Số liệu dưới đây tính trực tiếp từ `data/lo*/prelabel.json` (giới hạn `MAX_RANGE = 50 m`, tổng `1.060` box) và `ket-qua/flags.csv` (các cờ `E2`, `E3`, `E6` từ `src/batch_checks.py`). Mỗi ô ghi **`số box bị cờ / tổng box (tỉ lệ %)`**.

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | 10/29 (34%) | 22/55 (40%) | 24/57 (42%) | `flags.csv` (`E2:50, E3:1, E6:12`) · tổng `56/141 (39,7%)` |
| lo1 | Cyclist | 7/9 (78%) | 23/35 (66%) | 8/25 (32%) | `flags.csv` (`E2:35, E6:4`) · tổng `38/69 (55,1%)` |
| lo1 | Pedestrian | 0/1 (0%) | 2/3 (67%) | 4/5 (80%) | `flags.csv` (`E2:5, E3:1, E6:2`) · tổng `6/9 (66,7%)` |
| lo2 | Car | 1/17 (6%) | 3/17 (18%) | 4/27 (15%) | `flags.csv` (`E2:7, E3:1`) · tổng `8/61 (13,1%)` |
| lo2 | Cyclist | 0/3 (0%) | 5/16 (31%) | 4/11 (36%) | `flags.csv` (`E2:5, E3:8`) · tổng `9/30 (30,0%)` |
| lo2 | Pedestrian | 1/3 (33%) | 0/5 (0%) | 1/5 (20%) | `flags.csv` (`E2:2, E6:1`) · tổng `2/13 (15,4%)` |
| lo2 | Truck | 0/3 (0%) | 1/3 (33%) | 0/2 (0%) | `flags.csv` (`E2:1`) · tổng `1/8 (12,5%)` |
| lo2 | Bus | 0/0 (—) | 0/0 (—) | 1/2 (50%) | `flags.csv` (`E3:1`) · tổng `1/2 (50,0%)` |
| lo3 | Car | 4/31 (13%) | 6/43 (14%) | 23/64 (36%) | `flags.csv` (`E2:30, E3:1, E6:4`) · tổng `33/138 (23,9%)` |
| lo3 | Cyclist | 4/9 (44%) | 5/15 (33%) | 6/14 (43%) | `flags.csv` (`E2:15`); **70,0% (7/10) cặp song song `<8 m` ngược yaw (`E1`)** |
| lo3 | Pedestrian | 0/0 (—) | 1/3 (33%) | 2/4 (50%) | `flags.csv` (`E2:2, E3:1`) · tổng `3/7 (42,9%)` |
| lo4 | Car | 17/28 (61%) | 24/51 (47%) | 24/56 (43%) | `flags.csv` (`E2:36, E3:48, E6:9`) · `0/135 (0%)` trong Bảng 4.3 · tổng `65/135 (48,1%)` |
| lo4 | Cyclist | 3/4 (75%) | 10/16 (62%) | 1/10 (10%) | `flags.csv` (`E2:14`) · tổng `14/30 (46,7%)` |
| lo4 | Pedestrian | 0/0 (—) | 0/2 (0%) | 2/3 (67%) | `flags.csv` (`E2:2, E3:1`) · tổng `2/5 (40,0%)` |
| lo5 | Car | 8/29 (28%) | 17/36 (47%) | 16/58 (28%) | `flags.csv` (`E2:36, E6:10`) · tổng `41/123 (33,3%)` |
| lo5 | Cyclist | 3/4 (75%) | 9/24 (38%) | 6/21 (29%) | `flags.csv` (`E2:18`) · tổng `18/49 (36,7%)` |
| lo5 | Pedestrian | 2/2 (100%) | 3/6 (50%) | 2/2 (100%) | `flags.csv` (`E2:7, E3:3`) · tổng `7/10 (70,0%)` |
| lo6 | Car | 29/32 (91%) | 32/51 (63%) | 32/45 (71%) | `flags.csv` (`E2:91, E6:8`) · tổng `93/128 (72,7%)` |
| lo6 | Cyclist | 9/9 (100%) | 25/31 (81%) | 6/19 (32%) | `flags.csv` (`E2:40`) · tổng `40/59 (67,8%)` |
| lo6 | Pedestrian | 0/0 (—) | 2/3 (67%) | 2/2 (100%) | `flags.csv` (`E2:4`) · tổng `4/5 (80,0%)` |

**Xu hướng theo khoảng cách & class:**
- **Ở vùng gần `< 15 m`:** Các lô sạch (`lo2`, `lo3`, `lo5` trên `Car`) có tỉ lệ cờ thấp (`6%–28%`), chủ yếu phát sinh từ `29` box ma trên xe thu dữ liệu (`< 1,5 m`). Ngược lại, `lo4 Car` (`61%`) và `lo6 Car/Cyclist` (`91%–100%`) nổ cờ dày đặc ngay ở `< 15 m` vì lỗi hệ thống (`L-SIZE`, `L-Z`).
- **Ở vùng xa `30–50 m`:** Point cloud thưa khiến `E6` (`< 5` điểm) và `E2` (vỉa hè/mặt đường dốc, ước lượng `ground_z` ít điểm) tăng lên, thấy rõ ở `lo3 Car` (`13% → 14% → 36%`) và `lo1 Pedestrian` (`0% → 67% → 80%`).
- **Với `Cyclist` và `Pedestrian`:** Tỉ lệ cờ trên `Pedestrian` cao (`40–80%` ở nhiều lô) nhưng cỡ mẫu rất nhỏ (`5–13` box/lô) và kích thước tự nhiên nhỏ nên rất nhạy với sai số `ground_z` và ngưỡng Bảng 4.3 (`0,3–0,9 m`).

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | `cảm biến` | Toàn bộ 219 box đều bị dịch `(+0,40; −0,35) m` so với cụm điểm LiDAR (`med_dx=+0,188`, `med_dy=−0,175`, `18` cờ `E6`). Dịch ngược `(−0,40; +0,35) m` khớp cụm điểm đồng đều cho cả `Car`, `Cyclist` và `Pedestrian` (`+50,5%` điểm, `E6: 18 → 5`), đặc trưng của sai lệch hiệu chuẩn ngoài (extrinsic/frame offset) giữa hệ toạ độ dự đoán và LiDAR. |
| lo2 | `model` | Không có lỗi cả lô (`L-NONE`, tối ưu dịch `(0,0; 0,0)`). Các lỗi lẻ (`12% E3` ở `Cyclist`, `1` `Bus` ngắn `6,35 m`, `1` `Truck` rộng `3,38 m`, `1` `E6` gần xe thu) xuất phát từ dự đoán hình học thiếu ổn định của model PointPillars trên vật thể ít gặp hoặc bị che khuất. |
| lo3 | `model` | Không có lỗi cả lô (`L-NONE`, `Car PCA yaw diff = −0,3°`, `Ped gz_off = +0,005 m`). Kiểm tra CVAT trên 6 box cho thấy các lỗi thực tế là box ma `E6` (`#3`, `#67`, `#71`) và hướng lẻ `E1` (`#91`), trong khi `#49`, `#60` vốn đúng chiều — hoàn toàn phù hợp với nhiễu dự đoán cục bộ của model chứ không phải lỗi quy ước yaw cả lô. |
| lo4 | `quy trình` | Chỉ riêng `Car` (`135` box) bị co kích thước đồng loạt về `3,54 × 1,49 × 1,27 m` (`0/135 = 0,0%` đạt Bảng 4.3, `48` box `E3`), trong khi `Cyclist` (`1,90 × 0,68 × 1,77 m`, `96,7%` đạt Bảng 4.3) vẫn bình thường. Phù hợp với lỗi cấu hình/hệ số scale hoặc anchor riêng cho `Car` trong pipeline tiền xử lý/hậu xử lý của lô. |
| lo5 | `model` | Không có lỗi cả lô (`L-NONE`). `10` box `E6` (có `5` box ma `< 1,5 m` trên xe thu) và `7` box `E2` trên `Pedestrian` (`n=10`) xuất phát từ nhiễu dự đoán của model ở vùng nhiều vật cản/điểm phản xạ xe mình và địa hình vỉa hè. |
| lo6 | `cảm biến` | Toàn bộ `Car`, `Cyclist`, `Pedestrian` đều bị nâng độ cao đáy `~+0,52 m` (`gz_off`: Car `+0,518 m`, Cyclist `+0,555 m`, Ped `+0,873 m`; `E2 = 135/192 = 70,3%`). Lệch trục `z` đồng nhất trên mọi class cho thấy sai lệch hiệu chuẩn chiều cao cảm biến/mặt đường (`z`-offset) của cả lô. |

## 4. So với Day 24

Đối chiếu kết quả T1 trên frame Day 24 `s01f03` (trong `ket-qua/prelabel_report.md`) với 6 lô Day 25:

1. **Điểm yếu 1 ở Day 24 — Box ma & box `score` thấp bị giữ/không bị lọc (`E6`):** Ở Day 24 `s01f03`, `checks.py` bắt được `p21` (`Car`, score `0,40`, `E6/R_GHOST` 0 điểm) nhưng bỏ sót `p29` (`Cyclist`, score `0,22` xa ego phải xoá), và pre-label có tới `11/29` box bị xoá (`37,9%`). Sang Day 25, cùng một kiểu lỗi model này lặp lại trên cả 6 lô: tổng `29` box ma đè lên chính xe thu dữ liệu (`< 1,5 m`, `pp_score` thấp `0,34–0,51` hoặc trống) vẫn vượt qua rule `< 5` điểm vì phản xạ từ thân xe mình tạo `200–650` điểm.
2. **Điểm yếu 2 ở Day 24 — Thiếu box thật (`E5`) & chi phí chỉnh sửa hình học còn cao sau lượt sửa đầu:** Ở Day 24 `s01f03`, ngay cả sau khi người gán sửa tay 10 box, bản `t1_final.csv` vẫn lệch bản v1 với công sửa `8,6` (`4` box thêm mới `E5` và `8` box phải sửa tiếp hình học). Điều này cho thấy khi mở box thủ công người gán dễ tập trung vào box có sẵn mà bỏ sót vật thật (`E5`) hoặc ước lượng kích thước/tâm chưa chuẩn.
3. **Khác biệt bản chất lỗi người gán (Day 24) vs lỗi hệ thống của lô (Day 25):** Lỗi ở Day 24 là lỗi đơn lẻ theo từng box do người gán bỏ sót (`E5`), kéo lệch vài cạnh (`E3`) hoặc không xoá box điểm thấp (`E6`), sửa được tại chỗ bằng thao tác từng box. Ngược lại, trong Day 25, 3/6 lô (`lo1`, `lo4`, `lo6`) mang lỗi đồng loạt do cảm biến/pipeline (`L-XY`, `L-SIZE`, `L-Z`); nếu vẫn sửa từng box như Day 24 thì tốn hàng trăm lượt và dễ bỏ sót lỗi toàn lô (như `lo1`: lượt sửa đầu chỉ xoá/sửa 5 box lẻ và bỏ sót `L-XY`, đến vòng 3 mới phát hiện).

## 5. Chưa xem

- **Class ít mẫu (`Pedestrian` toàn bộ 6 lô, `Truck` và `Bus` chỉ có ở `lo2`):** Tổng cộng chỉ có `50` `Pedestrian`, `11` `Truck` (`8` trong `50 m`) và `4` `Bus` (`2` trong `50 m`) — mẫu quá nhỏ để kết luận lỗi cả lô bằng thống kê; hiện mới mở xác minh 1 `Bus` và 1 `Truck` ở `lo2`, chưa mở hết `Pedestrian` ở `lo4`, `lo5`, `lo6`.
- **Box ngoài bán kính `50 m`:** Có `32` box nằm ngoài `MAX_RANGE = 50 m` (`lo1: 1`, `lo2: 31`, tổng gốc `1.092` so với `1.060` box trong `50 m`) bị `src/batch_checks.py` bỏ qua khi chấm chỉ số lô; ngoài `lo2 s02f22:p1` và `s05f28:p27` đã kiểm ở vòng 2, phần còn lại chưa kiểm.
- **Kiểm tra toàn diện lỗi `E5` (thiếu box) và `E8` (sai cờ `occluded`) trên đủ 36 frame:** `src/batch_checks.py` chưa có rule tự động bắt `E5` và `E8`, nhóm mới kiểm theo số box được mở trong `audit_log.csv` (`38/40` lượt đã ghi nhận).
- **Xác minh `lo1` sau phép dịch `L-XY`:** phép dịch được kiểm bằng số điểm LiDAR trên toàn lô; còn 2 lượt mở box để xác minh trực quan trên 2 box khác.
