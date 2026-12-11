# Ghi chú script · Nhóm 01 – Ratdenghi

Người phụ trách: P1

## 1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào

Các ngưỡng dự kiến theo audit_plan.md:

- L-Z: trung vị đáy box lệch trên 0,3 m so với tham chiếu.
- L-SIZE: trung vị kích thước lệch trên 15% so với các lô khác hoặc tỷ lệ box ngoài Bảng 4.3 vượt 30%.
- L-XY: độ lớn vector lệch tâm trung vị trên 0,3 m.
- L-YAW: tỷ lệ Cyclist lệch hướng trên 135° so với Car gần nhất trong bán kính 8 m vượt 50%.
- Thống kê có dưới 10 mẫu hợp lệ chỉ dùng làm tín hiệu tham khảo.

Các ngưỡng trên sẽ được đối chiếu với script thực tế của P2.

## 2. Cảnh báo nhầm đã thấy

Chưa có kết quả chạy script và kiểm định thực tế.

Các nguy cơ cảnh báo nhầm dự kiến:

- L-Z: đường dốc hoặc mặt đường không phẳng.
- L-SIZE: phương tiện có kích thước đặc biệt.
- L-XY: point cloud thưa hoặc vật thể bị che khuất.
- L-YAW: Cyclist thực sự di chuyển ngược chiều Car.
- Class có ít box, đặc biệt Bus và Truck chỉ xuất hiện trong lo2.

Sẽ bổ sung tên lô, số liệu và bằng chứng sau T4.

## 3. Thứ script không bắt được và cách nhóm bù bằng cách mở box

Các hạn chế dự kiến:

- Thiếu box cho vật thể có thật.
- Box ma nhưng vẫn chứa một số điểm LiDAR.
- Sai class khi kích thước các class tương đồng.
- Sai hướng đầu–đuôi dù kích thước box hợp lý.
- Lỗi cục bộ bị che khuất bởi thống kê trung vị.

Nhóm bù bằng cách chọn box cảnh báo mạnh kết hợp mẫu ngẫu nhiên, xem view bên, BEV và camera trong ngân sách 40 lượt.

Riêng L-YAW cần xem camera ít nhất 2 lần để xác nhận.

Chưa có kết luận thực nghiệm. Cập nhật sau khi nhận batch_report.json và kết quả kiểm định.