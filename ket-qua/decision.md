# Quyết định cho 6 batch · Nhóm 01

Seed QC: `random.seed("01")` · lệnh: `python scripts/qc_sample.py draw data --group 01 --fixed ket-qua --out ket-qua/qc.csv` · số box: 60 (lo1 11 · lo2 9 · lo3 13 · lo4 8 · lo5 8 · lo6 11)

QC rút trên bản cuối của từng lô: `lo1_fixed.json`, `lo2_fixed.json`, `lo3_fixed.json`, `lo4_fixed.json`, `lo6_fixed.json` và pre-label gốc của lo5. Sau khi rút mẫu, nhóm không sửa lô nào nữa.

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | Release | L-NONE | _chờ QC_ /11 | _chờ QC_ | – | Đáy so với mặt đất Car +0,07, Cyclist +0,21 m (< 0,3); lỗi lẻ đã sửa: 3 box ma, 2 box E2 |
| lo2 | Release | L-NONE | _chờ QC_ /9 | _chờ QC_ | – | Car +0,08 m so với mặt đất, 53% trong Bảng 4.3; cờ L-XY là nhầm (lệch tâm ra xa xe thu như mọi lô); 4 box E3 đã sửa |
| lo3 | Release | L-NONE | _chờ QC_ /13 | _chờ QC_ | – | Car đáy −1,73 m, 61% trong Bảng 4.3; 4 box ma, 3 box E2, 2 box E3 đã sửa |
| lo4 | Release | L-SIZE (Car), đã sửa | _chờ QC_ /8 | _chờ QC_ | quy trình | Car 3,54 → 4,07 m dài, 0% → 53% trong Bảng 4.3, E3 49 → 2; xác minh 2 box (TK-2) |
| lo5 | Release | L-NONE | _chờ QC_ /8 | _chờ QC_ | – | Car +0,14 m so với mặt đất, 69% trong Bảng 4.3; soi 4 box: 3 lỗi lẻ (2 box ma, 1 Pedestrian lơ lửng), giữ pre-label gốc |
| lo6 | Release | L-Z (cả lô), đã sửa | 1/11 | 0 | quy trình | Đáy Car so với mặt đất +0,52 → +0,02 m, E2 135 → 76; xác minh 2 box (TK-1); QC: 1 Cyclist còn nổi +0,51 m (lỗi lẻ) |

Luật quyết định nhóm dùng: giữ luật trong README. Quyết định áp cho bản sau sửa. Lô đã sửa xong lỗi cả lô (lo4, lo6) và đã xác minh thì chọn Release, không chọn Rework chỉ vì bản gốc từng hỏng. Lỗi lẻ còn lại ghi vào phiếu lỗi (TK-3: box ma đè lên xe thu dữ liệu ở cả 6 lô). Cờ của `batch_report_sau_sua.json` còn bật ở các lô được đọc từng cái theo `evidence`: L-Z ở lo1, lo3, lo4 là do so đáy box với `REF_BASE` toàn cục thay vì mặt đất quanh box; L-Z ở lo5, lo6 chỉ do Pedestrian (n = 10 và n = 5, dưới ngưỡng 10 cặp hợp lệ của kế hoạch); L-SIZE bật ở cả 6 lô vì ngưỡng 80% trong Bảng 4.3 cao hơn mọi lô (51–69%). Không cờ nào cho thấy một lô lệch rõ hơn hẳn các lô khác sau sửa. Nếu QC thấy cùng một lỗi lặp trên nhiều box của một lô, nhóm đổi lô đó sang Hold hoặc Rework.
