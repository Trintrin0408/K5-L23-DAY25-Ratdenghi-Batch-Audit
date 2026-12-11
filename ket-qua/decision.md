# Quyết định cho 6 batch · Nhóm 01

Seed QC: `random.seed("01")` · lệnh: `python scripts/qc_sample.py draw data --group 01 --fixed ket-qua --out ket-qua/qc.csv` · số box: 60 (lo1 11 · lo2 9 · lo3 13 · lo4 8 · lo5 8 · lo6 11)

QC rút trên bản cuối của từng lô: `lo1_fixed.json`, `lo2_fixed.json`, `lo3_fixed.json`, `lo4_fixed.json`, `lo6_fixed.json` và pre-label gốc của lo5. Lần rút đầu bị bỏ vì sau đó nhóm phát hiện lo1 lệch vị trí cả lô và sửa thêm; mẫu hiện tại rút lại sau khi sửa lo1, giữ kết quả của 8 box lo6 trùng với lần đầu.

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | Release | L-XY (cả lô), đã sửa | 3/11 | 0 | cảm biến | Mọi box lệch (+0,40; −0,35) m so với cụm điểm; dịch ngược: điểm trong box 30 409 → 45 596 (+50%), box < 5 điểm 15 → 5; 5 lô khác không lệch. Lỗi lẻ đã sửa: 3 box ma, 2 box E2. QC: 3 box E2 lẻ (2 nổi, 1 chìm), 27% < 30%, không lặp thành lỗi cả lô |
| lo2 | Release | L-NONE | 3/9 | 1 | – | Car +0,08 m so với mặt đất, 53% trong Bảng 4.3; cờ L-XY là nhầm (lệch tâm ra xa xe thu như mọi lô); 4 box E3 đã sửa. QC: 4 lỗi khác mã nhau (E2, E3, E4, E6), không mã nào lặp; lỗi `nang` duy nhất là box ma ở xe thu dữ liệu, đã ghi trong TK-3 |
| lo3 | Release | L-NONE | 0/13 | 0 | – | Car đáy −1,73 m, 61% trong Bảng 4.3; 4 box ma, 3 box E2, 2 box E3 đã sửa |
| lo4 | Release | L-SIZE (Car), đã sửa | 0/8 | 0 | quy trình | Car 3,54 → 4,07 m dài, 0% → 53% trong Bảng 4.3, E3 49 → 2; xác minh 2 box (TK-2) |
| lo5 | Release | L-NONE | 2/8 | 0 | – | Car +0,14 m so với mặt đất, 69% trong Bảng 4.3; soi 4 box: 3 lỗi lẻ (2 box ma, 1 Pedestrian lơ lửng), giữ pre-label gốc; QC: 2 Cyclist E2, một nổi +0,8 m, một chìm −0,55 m (lệch hai chiều ngược nhau nên là lỗi lẻ) |
| lo6 | Release | L-Z (cả lô), đã sửa | 1/11 | 0 | cảm biến | Đáy Car so với mặt đất +0,52 → +0,02 m, E2 135 → 76; xác minh 2 box (TK-1); QC: 1 Cyclist còn nổi +0,51 m (lỗi lẻ) |

Luật quyết định nhóm dùng: giữ luật trong README. Quyết định áp cho bản sau sửa. Lô đã sửa xong lỗi cả lô (lo1, lo4, lo6) và đã xác minh thì chọn Release, không chọn Rework chỉ vì bản gốc từng hỏng. Lỗi lẻ còn lại ghi vào phiếu lỗi (TK-3: box ma đè lên xe thu dữ liệu ở cả 6 lô). Cờ của `batch_report_sau_sua.json` còn bật ở các lô được đọc từng cái theo `evidence`: L-Z ở lo1, lo3, lo4 (Cyclist) là do so đáy box với `REF_BASE` toàn cục thay vì mặt đất quanh box; L-Z ở lo5, lo6 chỉ do Pedestrian (n = 10 và n = 5, dưới ngưỡng 10 cặp hợp lệ của kế hoạch); L-SIZE bật ở cả 6 lô vì ngưỡng 80% trong Bảng 4.3 cao hơn mọi lô (51–69%). Cờ L-XY ở lo2 (Car dx +0,46 m) là nhầm: LiDAR chỉ quét mặt xe hướng về xe thu, nên tâm cụm điểm lệch về phía xe thu ở mọi lô (lo2: xe bên trái +1,4 m, bên phải −1,0 m, đổi dấu theo phía), và dịch thử lo2 không làm tăng số điểm trong box. Không cờ nào cho thấy một lô lệch rõ hơn hẳn các lô khác sau sửa. Nếu QC thấy cùng một lỗi lặp trên nhiều box của một lô, nhóm đổi lô đó sang Hold hoặc Rework.
