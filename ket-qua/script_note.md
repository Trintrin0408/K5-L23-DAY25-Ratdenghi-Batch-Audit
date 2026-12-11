# Ghi chú script · Nhóm 01 – Ratdenghi

Người phụ trách: P1 – Nguyễn Thị Ngọc Mai

Nguồn: `batch_report.json`, `flags.csv`, `audit_plan.md` và `tickets/TK-3.md`.

## 1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào

Các ngưỡng theo kế hoạch kiểm định:

- L-Z: trung vị đáy box hoặc độ lệch so với mặt đất vượt 0,3 m.
- L-SIZE: trung vị kích thước lệch trên 15% so với các lô khác hoặc tỷ lệ ngoài Bảng 4.3 vượt 30%.
- L-XY: độ lớn vector lệch tâm trung vị trên 0,3 m.
- L-YAW: Cyclist lệch yaw trên 135° so với Car gần nhất trong bán kính 8 m; tỷ lệ cảnh báo đề xuất trên 50%.
- Class có dưới 10 mẫu hợp lệ chỉ dùng làm tín hiệu tham khảo.

Script thực tế có các quy tắc batch_rule_base, batch_rule_size, batch_rule_xy, batch_rule_ground và batch_rule_flagged được thể hiện trong batch_report.json. Ngưỡng thực thi cần đối chiếu trực tiếp với src/batch_checks.py.

Kết quả chạy trên 6 lô ghi nhận 516 cờ: 400 E2, 66 E3 và 50 E6.

| Lô | Dấu hiệu nổi bật | Nhận định sơ bộ |
|---|---|---|
| lo1 | Cyclist n=69, median_base=-1,183 m so với -1,56 m, lệch +0,377 m; 90/219 box bị E2 | Nghi L-Z trên Cyclist |
| lo2 | Car n=61, median_dx=+0,461 m, median_dy=+0,060 m | Nghi L-XY trên Car |
| lo3 | Car n=138, median_base=-1,719 m; Cyclist n=38, median_base=-1,546 m | Chưa thấy lệch độ cao rõ trên hai class chính |
| lo4 | Car n=135, trung vị 3,54 × 1,49 × 1,27 m; inside_car=0; 49 cờ E3. Cyclist có median_base=-1,139 m | Nghi L-SIZE trên Car và L-Z trên Cyclist |
| lo5 | Car có median_ground_offset=+0,143 m; Cyclist +0,026 m; Pedestrian +0,494 m | Cần xác minh cảnh báo tập trung ở Pedestrian |
| lo6 | Car có median_base=-1,23 m, Cyclist=-0,89 m; ground_offset lần lượt +0,518 m và +0,555 m; 135/192 box bị E2 | Nghi L-Z trên nhiều class |

Các số liệu trên là kết quả sàng lọc, chưa thay thế xác minh trực quan.

## 2. Cảnh báo nhầm hoặc quá nhạy

### L-Z trên class ít mẫu

- lo3: Pedestrian chỉ có 7 box, trung vị đáy -1,73 m so với tham chiếu -1,46 m. Car và Cyclist có trung vị gần tham chiếu. Cần tránh suy rộng cảnh báo Pedestrian thành lỗi toàn lô.
- lo5: Pedestrian có 10 box, median_ground_offset=+0,494 m, trong khi Car và Cyclist lần lượt +0,143 m và +0,026 m. Chưa đủ bằng chứng để kết luận đây là cảnh báo nhầm hoặc lỗi cả lô.

### L-SIZE quá nhạy

Script gắn L-SIZE cho cả 6 lô.

Tuy nhiên, trung vị kích thước Car tại lo1, lo3, lo5 và lo6 vẫn nằm trong khoảng Bảng 4.3. Tỷ lệ inside_car lần lượt là 57,4%, 60,9%, 69,1% và 53,1%.

Cần phân biệt các box nằm sát biên kích thước với lỗi co giãn có hệ thống. lo4 nổi bật hơn vì 0/135 Car nằm hoàn toàn trong khoảng kích thước hợp lý.

### L-YAW

Không có cảnh báo L-YAW trong batch_report.json. Điều này không chứng minh toàn bộ hướng box đều đúng. Cần kiểm tra camera vì Cyclist có thể đi ngược chiều Car hợp lệ hoặc không có Car phù hợp trong bán kính 8 m.

## 3. Thứ script không bắt được và cách nhóm bù bằng mở box

TK-3 ghi nhận 29 box nghi là box ma đè lên xe thu dữ liệu, xuất hiện ở cả 6 lô.

Ví dụ lo6, frame s05f41, p23, pp_id=479: tâm cách gốc 0,29 m nhưng chứa 636 điểm LiDAR. Quy tắc E6 dựa trên số điểm quá ít không phát hiện được trường hợp này.

Các hạn chế khác:

- Thiếu box cho vật thể có thật.
- Sai class khi kích thước tương đồng.
- Sai hướng đầu–đuôi dù kích thước đúng.
- Lệch tâm điểm do che khuất hoặc phân bố LiDAR không đều.
- Lỗi cục bộ bị che khuất bởi thống kê trung vị.

Cách bù: chọn box có cảnh báo mạnh và box ngẫu nhiên đối chứng; xem BEV, view bên và camera; ghi mọi lượt mở vào audit_log.csv. Riêng L-YAW cần xác minh camera ít nhất 2 lần.

Chưa xác nhận cảnh báo nhầm bằng kiểm tra trực quan trong hồ sơ hiện có. Cần bổ sung kết quả T4 và báo cáo sau sửa trước khi kết luận cuối cùng.