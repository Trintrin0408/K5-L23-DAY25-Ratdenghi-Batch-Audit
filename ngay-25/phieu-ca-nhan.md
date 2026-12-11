# Phiếu cá nhân · Day 25

Điền trong lúc làm, trước khi Coach công bố đáp án ở T7: một dòng cho T1 và cho lô bạn phụ trách ở mỗi vòng T4. Sau T7, tự đối chiếu rồi viết câu cuối.

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | s01f03: pre-label tiết kiệm 62,2% so với vẽ tay 18 box (bản sửa); 67,5% so với Day 24 v1 (20 box) | pp cao ở Car gần ego, thấp ở Cyclist/Pedestrian xa; bản sửa còn lệch Day 24 v1 (công sửa 8,6) | Đã chạy đủ 3 lệnh cost, gửi Mai cùng `ket-qua/prelabel_report.md` |
| Lô của tôi ở vòng 1 | lo3: nghi lỗi cả lô ở đáy box Pedestrian (L-Z) và kích thước Car (L-SIZE); 25,7% box lệch đáy (E2) | L-Z: median base Ped −1,73 vs tham chiếu −1,46 (lệch 0,27 m); L-SIZE: trong Bảng 4.3 Car 0,61, Ped 0,71, Cyclist 0,97; L-OTHER: E2 47/183, E6 4, E3 2 | Gửi Tiến (vòng 2) mở 5 box: s03f45 p14 (Ped, E2 → kiểm L-Z), s03f14 p10 (Car, E3 → kiểm L-SIZE), s01f33 p15 (Car, E2 → frame 12/32 box E2, nghi cả lô), s03f45 p6 và s05f24 p31 (Car, E6 → nghi ghost) |
| Lô của tôi ở vòng 2 | lo1 và lo2 KHÔNG lỗi đáy cả lô (đo bằng `ground_z` thật từ PCD); lỗi rải rác từng box: lo1 nhiều E6 (ghost) + E2 cục bộ; lo2 nhiều E3 (Cyclist) + vài E6 | lo1 lệch base−ground median: Car +0,07, Cyclist +0,21, Ped +0,13 (đều <0,3); E2 90, E3 2, E6 19. lo2: Car +0,08, Truck −0,08, Cyclist +0,12, Ped +0,15; E2 15, E3 12, E6 4 | Mở ~5 box/lot nặng nhất: lo1 E6 s01f29 p4/p5, s03f21 p2 + E2 s01f59 p1/p2; lo2 s01f05 p5/p4, s05f28 p9/p27, s02f22 p1. KHÔNG áp `--dz -0.38` (REF_BASE đã bị ground_z bác bỏ) |
| Lô của tôi ở vòng 3 | lo6 SAU sửa (Mai dz ≈ −0,5) đã sát đất: median base−ground Car +0,018 (trước +0,518), Cyclist +0,054 (trước +0,554); Pedestrian còn +0,373 (5 mẫu) | Mở 2 box khác 4 box ticket: s01f56 p11 Car off +0,476→−0,024; s03f57 p12 Car off +0,599→+0,099 (đo `ground_z` từ PCD, nin 1139→1402 và 1235→1275) | Pedestrian còn cao +0,37 m — cần thêm mẫu/kiểm tra riêng; đã ghi 2 lượt `opened=Y` vào `ket-qua/audit_log.csv` |
| Một cảnh báo của script mà tôi cho là nhầm | | | |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | | | |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu:

## Exit ticket

Trả lời ba câu ở cuối báo cáo `report/team/<MSSV>_<HoTen>.md`. Báo cáo nằm trong `submit-d25` của nhóm và dùng cùng hạn nộp URL fork trên LMS.

1. Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.
2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.
3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?
