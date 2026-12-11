# Kế hoạch kiểm định · Nhóm 01 – Ratdenghi

Người phụ trách: P1

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

Dữ liệu ban đầu gồm 6 lô, 36 frame và 1.092 box, trong đó có 748 Car, 279 Cyclist, 50 Pedestrian, 11 Truck và 4 Bus.

Các giả thuyết được lập trước khi xem kết quả script và mở box kiểm định.

- **H1 – L-Z:** Một hoặc nhiều lô trong lo1–lo6 có Car bị lệch độ cao có hệ thống. Car xuất hiện đủ nhiều trong cả 6 lô nên có thể so sánh trung vị đáy box. Bác bỏ theo tiêu chí sàng lọc nếu độ lệch trung vị đáy so với tham chiếu không quá 0,3 m và không có chênh lệch bất thường so với các lô còn lại.
- **H2 – L-SIZE:** Một hoặc nhiều lô có kích thước Car hoặc Cyclist bị co giãn có hệ thống. Bác bỏ theo tiêu chí sàng lọc nếu trung vị các cạnh lệch không quá 15% so với trung vị cùng class của các lô còn lại và tỷ lệ box ngoài Bảng 4.3 không vượt 30%.
- **H3 – L-XY:** Một hoặc nhiều lô có Car bị dịch tâm trên mặt bằng. Bác bỏ theo tiêu chí sàng lọc nếu độ lớn vector lệch tâm trung vị không vượt 0,3 m và không xuất hiện hướng lệch nhất quán.
- **H4 – L-YAW:** Một hoặc nhiều lô có Cyclist bị ngược hướng có hệ thống. Bác bỏ theo tiêu chí sàng lọc nếu tỷ lệ Cyclist lệch yaw trên 135° so với Car gần nhất trong bán kính 8 m không vượt 50% và không cao bất thường so với các lô còn lại.

Việc bác bỏ theo ngưỡng thống kê không đồng nghĩa chứng minh lô hoàn toàn không có lỗi. Các cảnh báo cần được xác minh bằng box thực tế trước khi kết luận.

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box (z − h/2) | Tất cả class | Đáy tham chiếu trong README, mặt đất và các lô khác | Lệch trên 0,3 m |
| Trung vị dài, rộng, cao | Tất cả class | Bảng 4.3 và trung vị cùng class của các lô khác | Lệch trên 15% |
| Tỷ lệ box ngoài khoảng kích thước hợp lý | Tất cả class | Bảng 4.3 | Trên 30% |
| Vector lệch giữa tâm box và tâm điểm LiDAR bên trong | Car, Cyclist và class đủ mẫu | Các lô khác và ngưỡng lệch tâm | Độ lớn vector trung vị trên 0,3 m |
| Tỷ lệ Cyclist ngược hướng Car gần nhất trong 8 m | Cyclist | Các lô khác | Trên 50% số cặp hợp lệ, yaw lệch trên 135° |
| Tỷ lệ box bị cảnh báo theo mã E | Tất cả class | Các lô khác | Cao bất thường so với cùng class |

Ưu tiên phân tích thống kê Car và Cyclist vì cả 6 lô đều có đủ số lượng tương đối lớn.

Với class có dưới 10 box hoặc dưới 10 cặp hợp lệ, chỉ xem thống kê là tín hiệu tham khảo, không tự động kết luận lỗi cả lô.

Truck và Bus chỉ xuất hiện trong lo2 nên đối chiếu với Bảng 4.3, tham chiếu độ cao và bằng chứng trực quan thay vì so sánh giữa các lô.

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 4 | 2 | 1 | 7 |
| lo2 | 0 | 4 | 2 | 1 | 7 |
| lo3 | 0 | 4 | 2 | 1 | 7 |
| lo4 | 0 | 4 | 2 | 0 | 6 |
| lo5 | 0 | 4 | 2 | 0 | 6 |
| lo6 | 0 | 4 | 2 | 1 | 7 |
| **Cộng** | **0** | **24** | **12** | **4** | **40** |

Ngân sách trên giả định T1 sử dụng frame riêng của Day 24, không thuộc 6 lô Day 25. Nếu T1 có sử dụng box thuộc 6 lô, phải cập nhật số lượt thực tế và giảm ngân sách các vòng tương ứng trước khi khóa kế hoạch.

Cách rút box:

- Lô có cảnh báo: chọn 3 box có cảnh báo mạnh, ưu tiên các frame khác nhau, và 1 box ngẫu nhiên để đối chứng.
- Lô không có cảnh báo: chọn tối đa 4 box ngẫu nhiên, ưu tiên phân bố theo class và frame.
- Sử dụng seed 42 cho việc chọn mẫu ngẫu nhiên.
- Vòng 3 chọn 2 box khác với vòng 2 để xác minh độc lập.
- Lượt dự phòng dùng khi bằng chứng chưa đủ hoặc cần xác minh class ít mẫu.
- Mọi lượt mở phải ghi opened=Y trong audit_log.csv, kèm mã vai P1–P5.

## 4. Khi nào dừng, khi nào kết luận

- Script cảnh báo một batch: mở tối đa 4 box theo ngân sách cơ bản; chỉ dùng thêm lượt dự phòng khi cần thiết và có ghi lý do.
- Kiểm tra view bên đối với lỗi độ cao; BEV đối với lỗi kích thước và lệch tâm; camera đối với lỗi hướng và class.
- Coi batch chưa có bằng chứng lỗi hàng loạt khi các thống kê không lệch rõ so với các lô khác, đồng thời mẫu kiểm tra ngẫu nhiên không cho thấy lỗi lặp nhất quán.
- Kết luận lỗi hàng loạt khi có thống kê bất thường trên class đủ mẫu, ít nhất 3 box thuộc các frame khác nhau xác nhận cùng một kiểu lỗi, và độ lệch rõ hơn các lô khác hoặc tham chiếu phù hợp.
- Không kết luận lỗi cả lô chỉ từ một box hoặc chỉ từ pp_score.
- Dừng mở box khi đủ bằng chứng hoặc hết ngân sách được cấp.
- Nếu bằng chứng còn mâu thuẫn hoặc mẫu quá nhỏ, ghi nhận chưa đủ bằng chứng và cân nhắc Hold.
- Chỉ giữ phép sửa hàng loạt nếu báo cáo sau sửa và kiểm tra độc lập cho thấy chất lượng được cải thiện.
- Quyết định Release, Hold hoặc Rework dựa trên phiên bản cuối của lô.
- Riêng cảnh báo L-YAW, phải xem ảnh camera ít nhất 2 lần để xác nhận hướng thực tế trước khi sửa cả lô.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- Chưa có thay đổi.
