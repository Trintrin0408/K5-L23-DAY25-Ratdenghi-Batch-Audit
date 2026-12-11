# Báo cáo cá nhân · Day 25

- **Họ và tên:** Nguyễn Anh Tiến
- **MSSV:** `120` (đầy đủ: `2A202603120`)
- **Nhóm:** `01` – Ratdenghi · **Lớp:** `L2`
- **Mã vai:** `P3` · Phụ trách nhật ký (`audit_log.csv`, `fix_log.csv`), sổ ngân sách 40 lượt mở box, báo cáo lỗi model (`model_defect_report.md`), máy giữ task CVAT `lo4`.

## 1. Phần việc đã thực hiện

1. **Chuẩn bị môi trường & nâng cấp CVAT local (`v2.83.0`):**
   - Cài đặt `.venv` theo `requirements.txt`, kiểm tra `check_setup.py` đạt chuẩn, tải và giải mã gói `d25-lots.enc` (`163.952.712` byte) thành công vào `data/` (`lo1`–`lo6`).
   - Nâng cấp Docker CVAT local từ `v2.75.0` lên `v2.83.0` để khớp `cvat-sdk==2.83.*` (`check_setup.py --data data --cvat-url http://localhost:8080` đạt `Sẵn sàng`).
   - Tạo 3 task 3D trên CVAT local kèm đầy đủ thuộc tính `pp_id`, `pp_score`, `warn`: `D25-01-lo4` (ID `39`, `170` cuboids), `D25-01-lo3` (ID `40`, `183` cuboids), `D25-01-lo3-fixed` (ID `41`, `183` cuboids).
2. **Sổ ngân sách & nhật ký (`ket-qua/audit_log.csv`, `ket-qua/fix_log.csv`):**
   - Tổng hợp nhật ký theo đúng mã vai `P1`–`P5` (không ghi tên thật) và đúng cấu trúc `scripts/audit_report.py`.
   - Tổng ngân sách đã ghi nhận đến hiện tại: **`34 / 40` lượt `opened=Y`** (còn dư **`6`** lượt): `lo1: 7/7` (`P2: 5`, `P3: 2`), `lo2: 7/7` (`P2: 5`, `P3: 2`), `lo3: 6/7` (`P3: 6`), `lo4: 4/6` (`P4: 4`), `lo5: 6/6` (`P5: 4`, `P1: 2`), `lo6: 4/7` (`P1: 4`). Còn `6` lượt cho Vòng 3 của `lo4` và `lo6`.
3. **T4 · Vòng 1 & kiểm tra trực quan `lo4` (Task 39 `D25-01-lo4`):**
   - Phân tích `batch_report.json` và số liệu LiDAR của `lo4` (`170` box): phát hiện lỗi cả lô **`L-SIZE` trên `Car`** (`135` box, trung vị `3,54 × 1,49 × 1,27 m`, `0/135 = 0,0%` nằm trong Bảng 4.3, `48` cờ `E3`). Thử mô phỏng co giãn `--scale-l 1.15 --scale-w 1.16 --scale-h 1.17` giảm cờ `E3` từ `48 → 1` và nâng tỉ lệ đạt Bảng 4.3 lên `72/135 (53,3%)` (trung vị `4,07 × 1,72 × 1,49 m`).
   - Loại trừ cảnh báo nhầm `L-Z` trên `Cyclist` (`median_base=−1,139 m` nhưng lệch `ground_z` chỉ `+0,213 m < 0,3 m`).
   - Mở kiểm tra trực tiếp 4 box trên CVAT Task `39`: `#74` (`s03f52:p14`, `pp_id=792`) và `#130` (`s04f27:p1`, `pp_id=691`) **đúng chiều nhưng cuboid co nhỏ ôm sát vật thể (`E3`)** — xác nhận trực quan **`L-SIZE`**; còn `#26` (`s02f06:p26`, `pp_id=255`) và `#66` (`s03f52:p6`, `pp_id=432`) là box ma `E6`.
4. **T4 · Vòng 2 (`lo3` — thử `L-YAW` và hoàn tác về `L-NONE` sau khi kiểm CVAT):**
   - Thống kê ban đầu trên `lo3` gợi ý `7/10 (70,0%)` cặp `Cyclist–Car` song song `< 8 m` ngược hướng, nên đã chạy thử `scripts/fix_lot.py --class Cyclist --dyaw 3.1416` đẩy lên `D25-01-lo3-fixed` (Task `41`).
   - Khi mở kiểm tra trực tiếp `6` box trên CVAT: `#49` (`s03f14:p17`, `pp_id=101`) và `#60` (`s03f45:p3`, `pp_id=957`) sau xoay `+180°` bị **sai chiều** (tức bản gốc vốn đúng chiều), `#91` (`s03f45:p34`, `pp_id=565`) là lỗi lẻ `E1`, còn `#3` (`s01f33:p3`), `#67` (`s03f45:p10`), `#71` (`s03f45:p14`) là box ma `E6` (và `Pedestrian` `gz_off=+0,005 m` bác bỏ `L-Z`).
   - Theo đúng quy tắc lab (*"chỉ số/kiểm tra xấu đi thì hoàn tác và đưa bản thử ra khỏi `ket-qua/`"*), đã chuyển bản thử sang `local/lo3_fixed_reverted.json`, rút dòng sửa `lo3` khỏi `fix_log.csv`, giữ nguyên bản gốc `lo3` (**`L-NONE`**).
5. **T4 · Vòng 3 (xác minh `lo1_fixed.json` và `lo2_fixed.json`):**
   - **`lo2` (`L-NONE`):** Mở 2 box độc lập ở 2 phía đối xứng (`s01f05:p24` tại `x=+14,1 m`, `dx=+1,41 m`; `s04f12:p4` tại `x=−11,7 m`, `dx=−0,72 m`), xác nhận `batch_rule_xy` báo nhầm do LiDAR chỉ quét mặt gần xe, giữ `lo2_fixed.json` (`L-NONE`).
   - **`lo1` (phát hiện bỏ sót `L-XY`):** Mở 2 box độc lập (`s04f15:p1` `dx=+0,77, dy=−0,66`; `s03f49:p1` `dx=+1,58, dy=−0,27`). Khi dịch thử `dx=−0,40, dy=+0,35` (bản nháp `local/lo1_fixed_xy_candidate.json`), số điểm trong box tăng mạnh (`894 → 2.788` và `468 → 1.020`; toàn lô `30.406 → 45.767` điểm, `+50,5%`, `E6` giảm `18 → 5`). Đề nghị nhóm bổ sung phép dịch `L-XY` vào `ket-qua/lo1_fixed.json` trước mốc khoá bài.
6. **T5 · Báo cáo lỗi model (`ket-qua/model_defect_report.md`):**
   - Hoàn thiện đầy đủ bảng `class × khoảng cách (< 15 m, 15–30 m, 30–50 m) × batch`, phân tích nguyên nhân gốc cho đủ 6 lô, đối chiếu với 2 điểm yếu của Day 24 (`ket-qua/prelabel_report.md`), và liệt kê phần chưa kiểm.

## 2. Phiếu cá nhân (phần của `P3`)

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Dùng chung kết quả nhóm trên frame Day 24 `s01f03` (0 lượt mở thuộc 6 lô) | `prelabel -> bản sửa` tốn công `6,8` (tiết kiệm `62,2%`); còn lệch Day 24 v1 `8,6` chủ yếu do thiếu 4 box (`E5`) và chỉnh hình học | Giữ T1 = 0 trong sổ ngân sách 40 lượt |
| Lô của tôi ở vòng 1 (`lo4`) | Bị **`L-SIZE` trên `Car`** (đã xác nhận trên CVAT); cảnh báo `L-Z` trên `Cyclist` là nhầm | `135` `Car` có trung vị `3,54 × 1,49 × 1,27 m` (`0%` đạt Bảng 4.3, `48` cờ `E3`); kiểm tra CVAT `#74` và `#130` thấy cuboid co nhỏ ôm sát xe, còn `#26` và `#66` là `E6` | Chạy `fix_lot.py --class Car --scale-l 1.15 --scale-w 1.16 --scale-h 1.17 --keep-base` xuất `lo4_fixed.json` (giảm `E3` từ `48 → 1`) và kiểm tra vòng 3 |
| Lô của tôi ở vòng 2 (`lo3`) | **`L-NONE`** (hoàn tác phép xoay `L-YAW`, bác bỏ `L-Z`) | Sau khi xoay `+180°`, kiểm tra CVAT thấy `#49` (`s03f14:p17`) và `#60` (`s03f45:p3`) bị **sai chiều**, `#91` là lỗi lẻ `E1`, `#3/#67/#71` là box ma `E6`; `Ped` `gz_off=+0,005 m` | Đã hoàn tác `lo3_fixed.json` ra khỏi `ket-qua/` (`local/lo3_fixed_reverted.json`), giữ nguyên bản gốc `lo3` |
| Lô của tôi ở vòng 3 (`lo1`, `lo2`) | `lo2` đạt **`L-NONE`**; `lo1` **bị sót `L-XY`** trong `lo1_fixed.json` hiện tại | `lo2`: `dx` đổi dấu `+1,41 m` (`x>0`) và `−0,72 m` (`x<0`) theo mặt LiDAR; `lo1`: `s04f15:p1` tăng `894 → 2.788` điểm và `s03f49:p1` tăng `468 → 1.020` điểm dưới `dx=−0,40, dy=+0,35` | Báo `P2/P5` gộp phép dịch `dx=−0,40, dy=+0,35` vào `ket-qua/lo1_fixed.json` (từ `local/lo1_fixed_xy_candidate.json`) trước khi chạy QC |
| Một cảnh báo của script mà tôi cho là nhầm | `batch_rule_xy` trên `lo2 Car` (`L-XY`, `median_dx=+0,461 m`) | `Car` ở `x > 5 m` có `med_dx=+1,500 m`, còn ở `x < −5 m` có `med_dx=−1,042 m`: tâm điểm LiDAR bị kéo về phía bề mặt quay về ego chứ không phải box dịch | Bỏ qua cờ `L-XY` ở `lo2`; muốn script bớt báo nhầm cần đo độ lệch mặt gần hoặc đối chiếu hai phía đường |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Ngược lại: phép xoay cả lô `lo3` (`L-YAW`) định giữ nhưng xem CVAT lại phải **hoàn tác** | Số liệu cặp song song `< 8 m` (`7/10 = 70%`) tưởng bị ngược cả lô, nhưng nhìn camera thấy `#49` và `#60` xoay `+180°` thành sai chiều, còn `#3`, `#67`, `#71` là box ma `E6` | Hoàn tác `lo3_fixed.json`, chỉ giữ sửa cả lô ở `lo4` (`L-SIZE`), `lo1` (`L-XY`), `lo6` (`L-Z`) |

## 3. Số liệu gửi `P5` cho Slide 2 (Ngân sách đã dùng)

- **Kế hoạch gốc (`ket-qua/audit_plan.md`):** Tổng **`40`** lượt (`T1: 0`, `Vòng 2: 24`, `Vòng 3: 12`, `Dự phòng: 4`; chia `lo1:7, lo2:7, lo3:7, lo4:6, lo5:6, lo6:7`).
- **Đã ghi nhận trong `ket-qua/audit_log.csv`:** **`34 / 40` lượt `opened=Y`**, còn dư **`6` lượt**:
  - `lo1`: `7` lượt (`P2`: 5 vòng 2, `P3`: 2 vòng 3) — phát hiện `3 E6`, `2 E2`, `2 E7`.
  - `lo2`: `7` lượt (`P2`: 5 vòng 2, `P3`: 2 vòng 3) — phát hiện `4 E3` (lỗi lẻ), `3 OK`.
  - `lo3`: `6` lượt (`P3`: 6 vòng 2) — phát hiện `3 E6`, `1 E1` lẻ, `2 OK` (bác bỏ `L-YAW`, hoàn tác bản sửa).
  - `lo4`: `4` lượt (`P4`: 4 lượt vòng 2) — phát hiện `2 E3` (xác nhận `L-SIZE` trên `Car`), `2 E6`.
  - `lo5`: `6` lượt (`P5`: 4 lượt vòng 2, `P1`: 2 lượt vòng 3) — phát hiện `2 E6`, `2 E2`, `2 OK` (`L-NONE`).
  - `lo6`: `4` lượt (`P1`: 4 lượt vòng 2) — phát hiện `4 E2` (xác nhận `L-Z` trên `Car`, 2 box `Cyclist`/`Pedestrian` chưa đủ bằng chứng trực quan).
  - Quỹ còn lại **`6` lượt** dùng cho Vòng 3 xác minh sau sửa ở `lo4` và `lo6`.

## 4. Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - **Lỗi một box (lỗi lẻ)** chỉ xảy ra cục bộ ở từng vật thể riêng lẻ (ví dụ một box bị thiếu điểm `E6`, lệch kích thước `E3` do che khuất, hay lỗi đặc trưng của model lặp đều ở mọi lô như 29 box ma gần gốc LiDAR) và không làm phân phối thống kê của cả class ở lô đó tách biệt khỏi phần còn lại. Ngược lại, **lỗi cả lô** là sai lệch có hệ thống lặp lại trên **hầu hết hoặc toàn bộ một class (hoặc mọi class) trong cùng một lô**, có thể sửa bằng một phép biến đổi chung (`fix_lot.py`) và chứng minh được bằng thống kê lô kết hợp kiểm tra nhiều frame độc lập.
   - **Ví dụ minh chứng (`L-SIZE` ở `lo4`):** Trên `135` box `Car` trong bán kính `50 m`, trung vị kích thước là **`3,54 × 1,49 × 1,27 m`** và tỉ lệ nằm trong Bảng 4.3 (`3,8–5,3 × 1,7–2,1 × 1,4–2,1 m`) là **`0 / 135 = 0,0%`** (`48` box dính cờ `E3`), trong khi các lô sạch đều đạt trung vị `~4,02–4,12 × 1,72–1,74 × 1,49–1,50 m`. Bất kỳ ai chạy `python src/batch_checks.py data --out ket-qua/batch_report.json` đều thấy ngay `inside_car: 0.0` và `median_lwh_car: {"l": 3.54, "w": 1.49, "h": 1.27}` để xác minh.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - **Tiêu chí giữ hay hoàn tác:** Chỉ **giữ** phép sửa cả lô khi (1) chạy lại `batch_checks.py --fixed ket-qua` cho thấy chỉ số lỗi mục tiêu giảm rõ rệt về vùng bình thường và không phát sinh cảnh báo mới nặng hơn, **đồng thời** (2) kiểm tra trực quan độc lập ở Vòng 3 trên tối thiểu **2 box khác chưa từng mở ở Vòng 2** (thuộc các frame khác nhau) xác nhận box mới khớp tốt hơn với point cloud và ảnh camera. Nếu chỉ số sau sửa xấu đi hoặc kiểm tra độc lập thấy box lệch hơn thì **hoàn tác** ngay và đưa tệp thử ra khỏi `ket-qua/`.
   - **Ví dụ áp dụng thực tế khi kiểm tra `lo3` (`L-YAW`):** Khi thử xoay `+180°` cho `38` `Cyclist` (`--dyaw 3.1416`), tỉ lệ ngược hướng so với `Car` song song `< 8 m` trên số liệu giảm từ `7/10 (70,0%)` xuống `3/10 (30,0%)`. Tuy nhiên khi kiểm tra trực quan trong CVAT (`D25-01-lo3-fixed`) trên các box `#49` (`s03f14:p17`) và `#60` (`s03f45:p3`), cả hai đều bị xoay thành **sai chiều**, đồng thời `#3`, `#67`, `#71` là box ma `E6`. Nhóm đã **hoàn tác** bản thử ra khỏi `ket-qua/` để tránh làm lô `lo3` tệ hơn bản gốc. Ngược lại, với `lo4` (`L-SIZE`), sau khi sửa `Car` bằng `--scale-l 1.15 --scale-w 1.16 --scale-h 1.17 --keep-base` (giảm cờ `E3` từ `48 → 1`, tỉ lệ trong Bảng 4.3 tăng `0,0% → 53,3%`), cần mở tối thiểu **2 box `Car` khác** ở Vòng 3 (ví dụ `s02f27:p1` và `s04f07:p3`) để xác minh kích thước ôm đúng vật thể trước khi giữ.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Vì lô có **dưới 8 box** đủ điều kiện QC (trong bán kính ngang `50 m`), nhóm phải xem hết toàn bộ `7` box đó và bắt buộc chọn quyết định **`Hold`** (giữ `Hold` cho đến khi nộp `submit-d25`).
   - Nhóm ghi lại đầy đủ ở **2 nơi**: (1) trong **`ket-qua/diagnosis.json`** tại mục của lô đó: đặt `"verdict": "Hold"`, điền `"qc_shortfall"` (ví dụ `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`) và bắt buộc điền `"root_cause"` hợp lệ (`"nhãn"`, `"model"`, `"cảm biến"`, hoặc `"quy trình"` — vì thiếu/sai `root_cause` ở phán quyết `Hold` cuối bị trừ nửa số điểm quyết định của lô); và (2) ghi rõ số box thực tế cùng lý do vào **`ket-qua/decision.md`**.
