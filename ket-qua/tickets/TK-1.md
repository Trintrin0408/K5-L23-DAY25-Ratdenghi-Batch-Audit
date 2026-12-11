# TK-1 · Nghi lỗi lệch độ cao có hệ thống tại lo6

- **Mã:** TK-1
- **Batch:** lo6
- **Mức:** chinh (đề xuất)
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Người phụ trách:** P1 – Nguyễn Thị Ngọc Mai

- **Hiện tượng:** 135/192 box (70,3%) bị cảnh báo E2. Trung vị đáy box của nhiều class cao hơn tham chiếu.

- **Bằng chứng:**
  - Car: 128 box, median_base=-1,230 m so với tham chiếu -1,740 m, lệch +0,510 m.
  - Cyclist: 59 box, median_base=-0,890 m so với tham chiếu -1,560 m, lệch +0,670 m.
  - Pedestrian: 5 box, median_base=-0,852 m so với tham chiếu -1,460 m, lệch +0,608 m.
  - Median_ground_offset của Car là +0,518 m (117 mẫu hợp lệ), Cyclist là +0,555 m (56 mẫu hợp lệ).
  - Nguồn: batch_report.json và flags.csv.

- **Ví dụ:** Chờ đối chiếu frame, box_id và kết quả mở box trong audit_log.csv.

- **Tác động:** Nếu xác nhận sai độ cao có hệ thống, dữ liệu có thể làm model học sai vị trí theo trục z và giảm chất lượng nhãn 3D.

- **Nguyên nhân gốc nghi vấn:** Sai lệch trong model hoặc quy trình xử lý tọa độ. Chưa đủ bằng chứng để phân biệt.

- **Đề nghị:** Kiểm tra quy ước tâm và đáy cuboid, mặt đất tham chiếu, hiệu chuẩn và phép biến đổi tọa độ. Nếu kiểm tra trực quan xác nhận lỗi, thử hiệu chỉnh dz khoảng -0,5 m và đo lại các chỉ số.

- **Đã làm:** Đã phân tích kết quả script. Chưa có tệp lo6_fixed.json và bằng chứng xác minh sau sửa trong repo hiện tại.