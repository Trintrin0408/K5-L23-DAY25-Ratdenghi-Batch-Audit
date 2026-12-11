# Phiếu cá nhân · Day 25 – P1

- Nhóm: 01 – Ratdenghi
- Mã vai: P1
- Họ tên: Nguyễn Thị Ngọc Mai
- Phụ trách: Kế hoạch kiểm định, mã lỗi, chẩn đoán và quyết định.

## Nhật ký nhận định cá nhân trước T7

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 – Frame đo mốc đối chiếu | Chờ kết quả T1 | | |
| Vòng 1 – lo1 | Chưa đánh giá | | |
| Vòng 1 – lo2 | Chưa đánh giá | | |
| Vòng 2 – lo6 | Chưa đánh giá | | |
| Vòng 3 – lo5 | Chưa đánh giá | | |
| Một cảnh báo của script mà tôi cho là nhầm | Chưa kiểm tra | | |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Chưa kiểm tra | | |

## Đối chiếu sau T7

Một điều tôi đổi hoặc vẫn còn phân vân:

Chưa có đáp án từ Coach.

## Exit ticket

### Câu 1

Lỗi cả lô khác lỗi một box thế nào? Nêu một mã L-* và một số đo đủ để người khác xác minh kết luận.

Trả lời sau khi có kết quả kiểm định.

### Câu 2

Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu chỉ số trước và sau sửa, cách xác minh trên box khác.

Trả lời sau khi hoàn thành T4.

Sau phép sửa lo1, em chạy lại batch_checks.py để đối chiếu với báo cáo ban đầu. Trung vị đáy Cyclist thay đổi từ -1,183 m thành -1,253 m, tiến gần tham chiếu -1,56 m. Số cờ E2 giảm từ 90 xuống 87 và tổng cờ giảm từ 110 xuống 104.

Tuy nhiên, độ lệch còn lại là +0,307 m, vẫn vượt ngưỡng 0,3 m. Vì vậy, giảm số cờ chưa đủ để kết luận đã sửa xong lỗi cả lô.

Để quyết định giữ hay hoàn tác phép sửa, cần kiểm tra ít nhất hai box khác với các box đã dùng để xác định phép sửa, đối chiếu đáy cuboid với mặt đất và điểm LiDAR. Nếu chỉ số tốt hơn nhưng hình học thực tế xấu đi hoặc phát sinh lỗi mới thì không được tự động giữ phép sửa.

Hiện em đã thực hiện đối chiếu bằng script; chưa có đủ bằng chứng xác minh trực quan độc lập trong hồ sơ để kết luận cuối cùng.
### Câu 3

Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

Chọn Hold. Kiểm tra toàn bộ 7 box hợp lệ và ghi qc_shortfall trong ket-qua/diagnosis.json, ví dụ: "Còn 7 box trong bán kính 50 m sau sửa". Ghi số lượng QC thực tế và lý do trong decision.md. Giữ quyết định Hold đến khi nộp bài.