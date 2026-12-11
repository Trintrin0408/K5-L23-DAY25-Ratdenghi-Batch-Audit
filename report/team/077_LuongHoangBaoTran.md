# Phiếu cá nhân · Day 25 (P4 · Trân)

Điền trong lúc làm, trước khi Coach công bố đáp án ở T7: một dòng cho T1 và cho lô bạn phụ trách ở mỗi vòng T4. Sau T7, tự đối chiếu rồi viết câu cuối.

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu (`s01f02`) | Pre-label trên `s01f02` có nhiều lỗi vị trí tâm và độ cao đáy | `checks.py` Day 24 báo 5 lỗi `E2` (`R_DAY`: `p9, p12, p21, p25, p27`) và 21 cảnh báo `E7` (`R_CENTER_OFFSET`) | Đối chiếu thêm với 10 box đầu Tiến sửa trên CVAT để biết lỗi `checks.py` bỏ sót |
| Lô của tôi ở vòng 1 (`lo5` · đọc script) | Nghi không có lỗi cả lô (hoặc chỉ lệch nhẹ cục bộ ở `Pedestrian` mẫu nhỏ `n=10`); các cờ `L-SIZE` và `L-Z` chủ yếu do ngưỡng script nhạy / mẫu nhỏ | `Car` (`n=123`): `4.12×1.74×1.50 m`, `inside=0.691`, `ground_offset=+0.143 m`; `Cyclist` (`n=49`): `inside=0.939`, `ground_offset=+0.026 m`; chỉ `Pedestrian` (`n=10`) bị `ground_offset=+0.494 m` và `inside=0.2`; `frac_e2=0.335` (61/182) | Giao Trinh (vòng 2) mở 4–5 box gồm `s01f18:p9` (`Car`, E2+E6), `s02f33:p2` (`Car`, E2+E6), `s01f18:p21` và `s02f33:p4` (`Pedestrian`, E2+E3) + 1 box thường để xác nhận |
| Lô của tôi ở vòng 2 (`lo4` · mở box & sửa) | Xác nhận `lo4` bị lỗi cả lô `L-SIZE` trên `Car` (co nhỏ ~15–20%); `Cyclist` không bị `L-Z` cả lô (chỉ lệch lẻ/box ma) | Mở `#74` (`s03f52:p14`, `3.72×1.44×1.24 m`) và `#130` (`s04f27:p1`, `3.80×1.39×1.21 m`): cuboid thu nhỏ ôm sát thân xe; `#26` (`s02f06:p26`) và `#66` là `E6`; `Cyclist` trung vị lệch `ground_z` chỉ `+0.213 m` (`< 0.3 m`), chỉ có box lẻ như `#77` bay `+0.83 m` | Sửa `Car` bằng `--class Car --scale-l 1.15 --scale-w 1.16 --scale-h 1.17 --keep-base` (`E3`: 48→1, trong Bảng 4.3: 0%→53.3%), không hạ `dz` cho `Cyclist`; chuyển Vòng 3 mở ≥ 2 box khác xác minh |
| Lô của tôi ở vòng 3 (`lo3` · xác minh sau sửa) | | | |
| Một cảnh báo của script mà tôi cho là nhầm | `lo4` bị `batch_rule_base` gắn cờ `L-Z` trên `Cyclist`, nhưng thực tế không phải lỗi cả lô | `median_base_cyclist = -1.139 m` (ref `-1.56 m`), nhưng đo thực tế theo `ground_z` trên 30 `Cyclist` chỉ lệch `+0.213 m` (`< 0.3 m`), không đồng nhất (chỉ có vài box lẻ bay cao như `#77` `+0.83 m`) | Không sửa `dz` toàn lô `Cyclist`, chỉ ghi nhận lỗi lẻ |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | | | |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:

## Exit ticket

Trả lời ba câu ở cuối báo cáo `report/team/<MSSV>_<HoTen>.md`. Báo cáo nằm trong `submit-d25` của nhóm và dùng cùng hạn nộp URL fork trên LMS.

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.
   - Lỗi một box là sai sót đơn lẻ/cục bộ (ví dụ ở `lo4`: `#26` `s02f06:p26` là box ma `E6`, hoặc `#77` Cyclist bay lẻ `+0.83 m`), còn **lỗi cả lô** là sai lệch hệ thống lặp lại trên cả một class trong lô.
   - Ví dụ mã **`L-SIZE`** ở **`lo4` (`Car`, `n=135`)**: trước sửa có **0% (`0/135`)** box nằm trong Bảng 4.3, kích thước trung vị `3.54 × 1.49 × 1.27 m` (nhỏ hơn chuẩn ~15–20%); mở kiểm tra `s03f52:p14` (`3.72×1.44×1.24 m`) và `s04f27:p1` (`3.80×1.39×1.21 m`) đều bị thu nhỏ ôm sát thân xe.
2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.
   - Giữ phép sửa khi chỉ số mục tiêu cải thiện rõ rệt, không làm xấu chỉ số khác và kiểm tra trực quan khớp vật thật; hoàn tác nếu chỉ số xấu đi hoặc box lệch khỏi point cloud/camera.
   - Ví dụ ở **`lo4` (`Car`)**: sau khi chạy `fix_lot.py` với `--class Car --scale-l 1.15 --scale-w 1.16 --scale-h 1.17 --keep-base`, số box `Car` vi phạm `E3` giảm từ **48 → 1** và tỉ lệ nằm trong Bảng 4.3 tăng từ **0% → 53.3%**. Để xác minh độc lập, ở Vòng 3 cần đẩy `lo4_fixed.json` lên CVAT và mở lại **≥ 2 box `Car` khác chưa từng mở ở Vòng 2** để kiểm tra kích thước ôm đúng thân xe và đáy box không bị lệch mặt đường.
3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?
   - Nhóm chọn quyết định **Hold** (và giữ Hold cho tới lúc nộp), ghi lý do vào trường **`qc_shortfall`** của lô đó trong **`ket-qua/diagnosis.json`** (kèm `root_cause`), đồng thời ghi số box thực tế vào **`ket-qua/decision.md`**. Khi rút mẫu, `qc_sample.py draw` sẽ lấy hết 7 box của lô đó và bù từ lô khác cho đủ 60 box.
