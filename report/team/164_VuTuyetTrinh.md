# Báo cáo cá nhân · Day 25

- MSSV: 164 (MSSV đầy đủ: 2A202603164)
- Họ và tên: Vũ Tuyết Trinh
- Nhóm: 01 · Lớp L2
- Mã vai: P5

## Phần việc của tôi

- Giữ máy chung: mở đủ 6 lô vào `data/`, chạy `check_setup.py` và `--counts` cho T2, gom tệp của nhóm vào `ket-qua/`.
- Giữ task CVAT `D25-01-lo6` trên máy của mình.
- Chép mẫu vào `ket-qua/`, push `audit_plan.md` trước 15:00, chạy `labkit` ở từng mốc.
- T4: vòng 1 đọc báo cáo script của lo6, vòng 2 mở box và sửa lo5, vòng 3 xác minh lo4.
- T5: viết phiếu lỗi `ket-qua/tickets/TK-3.md`.
- Gom QC 60 box, viết `decision.md`, `diagnosis.json`, `TK-2.md`, khoá bài (tag `lock-d25`), làm slide `ket-qua/present.pdf` và báo cáo nhóm, đặt tag `submit-d25`.
- Nhắc giờ và đổi vòng cho cả nhóm.

## Phiếu cá nhân

Điền trong lúc làm, trước khi Coach công bố đáp án ở T7.

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Sửa pre-label frame `s01f03` rẻ hơn vẽ tay khoảng 62%, nhưng chỉ đáng tin với Car gần, score cao | Công sửa 6,8 so với 18 nếu vẽ tay; 11 box phải xoá, phần lớn score thấp và ở xa (vd `p29` Cyclist 0,22) | Bản sửa vẫn lệch Day 24 v1 công 8,6, chủ yếu do 4 box bị sót (E5): khi soi lô cần để ý cả vật thiếu box |
| Lô của tôi ở vòng 1 (lo6) | Nghi `L-Z`: cả lô bị nâng khoảng +0,5 m | Đáy box trung vị Car −1,23 m, Cyclist −0,89 m (5 lô khác −1,62 đến −1,75 và −1,14 đến −1,58); đáy cao hơn mặt đất quanh box +0,52 m (Car) và +0,55 m (Cyclist); 70% box bị cờ E2 so với 26–41% ở lô khác, rải đủ 6 frame | Vòng 2 mở `pp_id` 876, 558, 996 (Car bị cờ E2, 3 frame khác nhau) và 661 (ngẫu nhiên seed 42), xem view Side. Nếu ≥ 3 box cùng lơ lửng thì sửa `--dz` khoảng −0,5. **Kết quả vòng 2 (Mai):** 2/4 box Car (`pp_id` 919, 39) lơ lửng rõ; sửa `--dz -0,5` cho 192 box, tôi chạy lại trên máy chung khớp số của Mai: E2 135 → 76 (40%, trong khoảng 26–41% của lô khác), E6 8 → 6, đáy Car so với đất +0,52 → +0,02 m |
| Lô của tôi ở vòng 2 (lo5) | `L-NONE`: không lỗi cả lô, chỉ có lỗi lẻ; không tạo `lo5_fixed.json` | Mở 4 box (theo gợi ý của Trân, bỏ s02f33 p4 vì xa 48 m, 13 điểm): `pp_id` 338 Car 0 điểm dù score 0,92 → E6; 166 Car 1 điểm, score 0,22 → E6; 487 Pedestrian có 122 điểm nhưng đáy cao hơn đất +0,74 m → E2 (kèm E3, dài 1,17 m); 374 Car không cờ → OK (đất +0,07 m, hướng khớp xe bên cạnh). Car toàn lô 4,12 × 1,74 × 1,50 m, đáy +0,14 m, giống các lô khác | 3 box sai đều là lỗi lẻ, không cùng một hướng lệch nên không sửa cả lô. 2 box ma đưa vào TK-3; nhóm quyết có `--drop` không. Đã dùng 4/6 lượt của lo5 |
| Lô của tôi ở vòng 3 (lo4) | `L-SIZE` chỉ ở Car: box bị thu nhỏ khoảng 0,86 lần, giữ nguyên đáy; phép sửa đã xác minh đúng | Car 3,54 × 1,49 × 1,27 m so với 4,04 × 1,74 × 1,50 m ở lô khác (tỉ lệ 0,88 · 0,86 · 0,85); 0% box trong Bảng 4.3; Cyclist, Pedestrian và đáy box bình thường | Kiểm tra `fix_log`: `--class Car`, hệ số khoảng 1,16, có `--keep-base`. Sau sửa kỳ vọng 4,11 × 1,72 × 1,48 m, 53% trong Bảng 4.3, đáy giữ −1,70 m. Mở 2 box khác vòng 2 (vd `pp_id` 156, 419). **Kết quả vòng 3:** Trân sửa l ×1,15, w ×1,16, h ×1,17, giữ đáy → Car 4,07 × 1,72 × 1,49 m, 99% không cờ E3 (trước 64%). Mở `pp_id` 156 (4,06 → 4,67 m, số điểm trong box 2 424 → 4 379) và 419 (4,00 → 4,60 m, 1 160 → 2 319): cả hai ôm trọn xe → OK, fix_log lo4 `rechecked=Y` |
| Một cảnh báo của script mà tôi cho là nhầm | `L-SIZE` của lo5 và lo6 là cảnh báo nhầm | Kích thước Car trung vị lo5 4,12 × 1,74 × 1,50 m và lo6 3,99 × 1,72 × 1,50 m, gần như các lô khác; rule bật vì ngưỡng "≥ 80% box trong Bảng 4.3" cao hơn cả 6 lô (51–69%) | Đề nghị Sang so với các lô khác thay vì ngưỡng cố định; script đang cảnh báo cả 6 lô |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | lo6 s05f41 p23 (`pp_id` 479) phải xoá (E6) | Kích thước bình thường (3,72 × 1,63 × 1,45 m), 636 điểm nên không bị cờ E3 hay E6; nhưng tâm box cách gốc LiDAR 0,29 m, tức đè lên chính xe thu dữ liệu. Cả 6 lô có 29 box như vậy (TK-3) | Mở trong CVAT, xem view Top và camera trước để xác nhận; nhóm quyết định có `--drop` các box này không |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: trước khi mở box tôi nghĩ cờ `L-Z` của lo5 có thể do mặt đất ước lượng sai ở vỉa hè. Mở `pp_id` 487 thấy box Pedestrian lơ lửng thật (+0,74 m) trong khi Car cùng lô nằm đúng đất, nên tôi đổi sang: lỗi lẻ của từng box Pedestrian, không phải lỗi cả lô. Mẫu Pedestrian chỉ có 10 box nên tôi vẫn không loại trừ hẳn lỗi riêng cho class này.

## Exit ticket

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.

   Lỗi cả lô là cùng một độ lệch lặp lại trên phần lớn box của một class trong lô, nên lô đó khác hẳn 5 lô còn lại; lỗi một box chỉ xảy ra ở box lẻ, các box khác cùng lô vẫn bình thường. Ví dụ `L-Z` ở lo6: đáy box Car cao hơn mặt đất quanh box trung vị **+0,52 m**, trong khi 5 lô khác chỉ +0,02 đến +0,14 m; **70%** box lo6 bị cờ E2 so với 26–41% ở lô khác, và rải đủ 6 frame. Ngược lại, ở lo5 box Pedestrian `pp_id` 487 lơ lửng +0,74 m nhưng Car cùng lô nằm đúng đất (+0,14 m), nên đó là lỗi một box (E2), không phải `L-Z`.

2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.

   Giữ phép sửa khi chỉ số của lỗi cả lô về khoảng của các lô khác mà không làm xấu chỉ số khác, và box chưa từng mở cũng khớp vật thật; hoàn tác nếu chỉ số không đổi, xấu đi, hoặc box lệch khỏi cụm điểm. Ở lo4 (`L-SIZE` Car), sửa `l ×1,15, w ×1,16, h ×1,17` giữ đáy: Car trong Bảng 4.3 **0% → 53%**, box cờ E3 **49 → 2**, đáy giữ nguyên −1,70 m. Tôi xác minh ở vòng 3 trên 2 box không mở ở vòng 2: `pp_id` 156 dài 4,06 → 4,67 m, số điểm trong box 2 424 → 4 379; `pp_id` 419 dài 4,00 → 4,60 m, 1 160 → 2 319. Cả hai ôm trọn xe trên CVAT nên giữ phép sửa (`fix_log` lo4 `rechecked=Y`).

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

   Chọn **Hold** và giữ Hold đến lúc nộp. Lệnh `qc_sample.py draw` lấy hết 7 box của lô đó và bù từ lô khác cho đủ 60; nhóm vẫn xem hết 7 box. Ghi lý do vào trường `qc_shortfall` của lô đó trong `ket-qua/diagnosis.json` (ví dụ "Còn 7 box trong bán kính 50 m sau sửa"), kèm `root_cause` hợp lệ, và ghi số box thực tế vào `ket-qua/decision.md`.
