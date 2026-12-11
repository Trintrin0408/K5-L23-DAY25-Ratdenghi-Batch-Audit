# TK-2 · Box Car ở lo4 bị thu nhỏ đều khoảng 0,86 lần

- **Mã:** TK-2
- **Batch:** lo4
- **Mức:** nang (nặng)
- **Trạng thái:** mở – đã sửa trong `lo4_fixed.json` và đã xác minh, chờ QC
- **Kiểu:** L-SIZE
- **Người phụ trách:** P5 – Vũ Tuyết Trinh (đọc lô vòng 3, xác minh phép sửa); P4 – Lương Hoàng Bảo Trân (sửa ở vòng 2)
- **Hiện tượng:** cả 135 box Car của lo4 nhỏ hơn các lô khác theo cùng một tỉ lệ trên cả 3 chiều: trung vị 3,54 × 1,49 × 1,27 m so với 4,04 × 1,74 × 1,50 m (tỉ lệ 0,88 · 0,86 · 0,85), và **0%** box Car nằm trong Bảng 4.3 (các lô khác 51–69%).
- **Bằng chứng:**
  - `batch_report.json`, lo4, `batch_rule_size`: `median_lwh_car` = 3,54 × 1,49 × 1,27, `inside_car` = 0,0 (n = 135). Năm lô còn lại: dài 3,99–4,39 m, rộng 1,72–1,83 m, cao 1,49–1,56 m.
  - Chỉ Car bị: Cyclist lo4 1,90 × 0,68 × 1,77 m, 97% trong Bảng 4.3, giống các lô khác. Đáy box Car vẫn ở −1,70 m (tham chiếu −1,74 m), tức box bị co về phía đáy chứ không bị nâng hay hạ.
  - `batch_report.json`, lo4, `batch_rule_flagged`: 49/170 box (28,8%) bị cờ E3, gần như toàn bộ là Car.
  - Mở box trong CVAT: box Car cắt mất một phần xe. Sau khi phóng to, số điểm LiDAR trong box tăng gần gấp đôi (`audit_log.csv` dòng 8–9): `pp_id` 156 từ 2 424 lên 4 379 điểm, `pp_id` 419 từ 1 160 lên 2 319 điểm.
- **Ví dụ:**
  - lo4 s04f07 p6 · `pp_id` 156 · Car · 4,06 × 1,58 × 1,29 m → sau sửa 4,67 × 1,83 × 1,51 m
  - lo4 s05f09 p5 · `pp_id` 419 · Car · 4,00 × 1,52 × 1,24 m → sau sửa 4,60 × 1,76 × 1,45 m
- **Tác động:** 135/170 box của lo4 (79%). Nếu Release bản gốc, model huấn luyện trên lô này sẽ học kích thước xe nhỏ hơn thật khoảng 14%. Box nhỏ cũng làm hỏng IoU khi đánh giá: một box Car đúng vị trí nhưng nhỏ 0,86 lần mỗi chiều chỉ còn IoU khoảng 0,64 với box chuẩn.
- **Đề nghị:** lỗi chỉ có ở một lô và chỉ ở một class, đều trên cả 3 chiều, nên nhiều khả năng nằm ở khâu xuất kết quả của lần chạy lo4 (một hệ số co giãn áp nhầm cho Car) hơn là ở trọng số model. Đội model nên kiểm tra cấu hình hậu xử lý và anchor của Car trong lần chạy lo4, và thêm bước kiểm tra tự động: trung vị kích thước từng class của mỗi lô phải nằm trong Bảng 4.3 trước khi giao lô.
- **Đã làm:** trong `lo4_fixed.json`, phóng to mọi box Car theo dài ×1,15, rộng ×1,16, cao ×1,17, giữ nguyên đáy (`fix_log.csv`, dòng lo4). Sau sửa: Car 4,07 × 1,72 × 1,49 m, 53% trong Bảng 4.3, E3 của lô giảm từ 49 xuống 2 box (`batch_report_sau_sua.json`). Đã mở 2 box khác vòng 2 để xác minh (`pp_id` 156, 419): cả hai ôm trọn xe, `rechecked = Y`. Còn lại: đáy box vẫn cao hơn mặt đất +0,3 m ở một số box, là lỗi lẻ có từ trước, không do phép sửa gây ra.
