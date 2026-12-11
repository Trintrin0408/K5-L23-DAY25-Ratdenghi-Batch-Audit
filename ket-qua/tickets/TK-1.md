# TK-1 · Lỗi nghi lệch độ cao có hệ thống tại lo6

- **Mã:** TK-1
- **Batch:** lo6
- **Mức:** chinh
- **Trạng thái:** mở – đã xác minh phép sửa, chờ QC cuối cùng
- **Kiểu:** L-Z
- **Người phụ trách:** P1 – Nguyễn Thị Ngọc Mai

## 1. Hiện tượng

135/192 box (70,3%) bị cảnh báo E2. Trung vị đáy cuboid của Car, Cyclist và Pedestrian đều cao hơn mức tham chiếu, cho thấy dấu hiệu sai lệch có hệ thống theo trục z.

## 2. Bằng chứng định lượng

| Class | Số box | Median base (m) | Tham chiếu (m) | Độ lệch (m) |
|---|---:|---:|---:|---:|
| Car | 128 | -1,230 | -1,740 | +0,510 |
| Cyclist | 59 | -0,890 | -1,560 | +0,670 |
| Pedestrian | 5 | -0,852 | -1,460 | +0,608 |

Trung vị độ lệch đáy box so với mặt đất cục bộ:

- Car: +0,518 m, 117 mẫu hợp lệ.
- Cyclist: +0,555 m, 56 mẫu hợp lệ.
- Pedestrian: +0,873 m, 5 mẫu hợp lệ.

Nguồn: `ket-qua/batch_report.json` và `ket-qua/flags.csv`.

## 3. Ví dụ và kết quả kiểm định trực quan

P1 đã mở 4 box thuộc 3 frame trong vòng 2:

| Frame | Box ID | pp_id | Class | Nhận định |
|---|---|---:|---|---|
| s01f43 | p3 | 919 | Car | Có dấu hiệu đáy box cao hơn mặt đất qua Side/Front |
| s01f56 | p2 | 612 | Cyclist | Nghi lệch tâm hoặc kích thước; chưa xác nhận E2 |
| s01f56 | p20 | 290 | Pedestrian | Điểm LiDAR thưa; chưa đủ bằng chứng xác nhận E2 |
| s03f57 | p1 | 39 | Car | Có dấu hiệu đáy box cao hơn mặt đất qua Front |

Hai box Car ở hai frame khác nhau hỗ trợ nghi vấn L-Z. Tuy nhiên, bằng chứng trực quan chưa đủ để khẳng định toàn bộ các class đều mắc cùng một lỗi.

Đã sử dụng 4 lượt mở box và gửi kết quả cho P3 tổng hợp vào `audit_log.csv`.

## 4. Tác động

Sai lệch độ cao có hệ thống có thể làm cuboid không bao phủ đúng vật thể, ảnh hưởng chất lượng nhãn 3D và khiến model học sai vị trí theo trục z.

## 5. Nguyên nhân gốc nghi vấn

Dữ liệu pre-label có dấu hiệu bị dịch cao theo trục z.

Chưa đủ bằng chứng xác định nguyên nhân chính xác nằm ở model PointPillars, hiệu chuẩn cảm biến, quy ước tâm/đáy cuboid hay quy trình chuyển đổi tọa độ.

## 6. Đề nghị

- Kiểm tra quy ước tọa độ, tâm và đáy cuboid.
- Kiểm tra hiệu chuẩn và mặt đất tham chiếu.
- Thử phép hiệu chỉnh độ cao và đánh giá lại bằng script.
- Xác minh độc lập trên các box khác với mẫu đã dùng để đề xuất phép sửa.

## 7. Đã làm

Đã áp dụng thử phép dịch dz=-0,5 m cho toàn bộ 192 box, không thay đổi kích thước, yaw hoặc số lượng box.

Lệnh thực hiện:

`python scripts/fix_lot.py data/lo6/prelabel.json --out local/trial_fixed/lo6_fixed.json --dz -0.5`

Kết quả:

| Chỉ số | Trước sửa | Sau sửa |
|---|---:|---:|
| Số box | 192 | 192 |
| E2 | 135 | 76 |
| E3 | 0 | 0 |
| E6 | 8 | 6 |
| Tổng cờ | 143 | 82 |
| Median base Car (m) | -1,230 | -1,730 |
| Median base Cyclist (m) | -0,890 | -1,390 |
| Median base Pedestrian (m) | -0,852 | -1,352 |
| Ground offset Car (m) | +0,518 | +0,018 |
| Ground offset Cyclist (m) | +0,555 | +0,055 |
| Ground offset Pedestrian (m) | +0,873 | +0,373 |

Tổng số cờ giảm 61, tương đương 42,66%. Quy tắc `batch_rule_base` chuyển từ flag=true sang flag=false.

P5 đã chạy lại script và xác nhận kết quả khớp.

Car và Cyclist đạt ngưỡng trung vị lệch mặt đất không quá 0,3 m. Pedestrian vẫn vượt ngưỡng nhưng chỉ có 5 mẫu, nên chưa áp dụng phép sửa bổ sung.

Bản sửa ứng viên đã được push lên GitHub:

- `ket-qua/lo6_fixed.json`
- `ket-qua/fix_log.csv`
- Commit nhật ký sửa: `fb773cd`.

## 8. Kết quả xác minh độc lập vòng 3

P2 đã kiểm tra hai box Car khác với bốn box P1 sử dụng ở vòng 2.

| Frame | Box ID | Ground offset trước (m) | Ground offset sau (m) | Điểm LiDAR trước | Điểm LiDAR sau | Kết quả |
|---|---|---:|---:|---:|---:|---|
| s01f56 | p11 | +0,476 | -0,024 | 1139 | 1402 | OK |
| s03f57 | p12 | +0,599 | +0,099 | 1235 | 1275 | OK |

Cả hai box đều có độ lệch mặt đất sau sửa nằm trong ngưỡng ±0,3 m. Số điểm LiDAR nằm trong cuboid tăng sau phép sửa.

Nguồn: audit_log.csv, reviewer=P2, pass=3.

Quyết định: giữ phép sửa dz=-0,5 m cho lo6. Bản sửa đã được xác minh độc lập trên hai mẫu Car; cập nhật rechecked=Y trong fix_log.csv.

Tuy nhiên, vẫn còn 76 cờ E2 và trung vị ground offset Pedestrian là +0,373 m. Chưa đủ bằng chứng để kết luận toàn bộ box đã đạt yêu cầu.

Trạng thái TK-1: phép sửa đã được xác minh và giữ lại; chờ QC cuối cùng để quyết định đóng phiếu lỗi và Release/Hold/Rework.