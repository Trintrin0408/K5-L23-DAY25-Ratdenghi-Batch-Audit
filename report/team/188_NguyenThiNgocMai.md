# Phiếu cá nhân · Day 25 – P1

## Thông tin cá nhân

- **Họ và tên:** Nguyễn Thị Ngọc Mai
- **MSSV:** 2A202603188
- **MSSV theo TEAM.md:** 188
- **Nhóm:** 01 – Ratdenghi
- **Lớp:** L2
- **Mã vai:** P1
- **Phụ trách:** Hướng dẫn kiểm định, kế hoạch audit, mã lỗi, chẩn đoán, nguyên nhân gốc và luật quyết định.

## 1. Nhật ký nhận định cá nhân trước T7

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
|---|---|---|---|
| T1 – Frame đo mốc đối chiếu | Pre-label có khả năng tiết kiệm công nhưng bản sửa chưa cải thiện so với Day 24 v1 | Frame s01f03; công sửa pre-label → bản sửa là 6,8; pre-label → Day 24 v1 là 6,5; bản sửa → Day 24 v1 là 8,6 | Đối chiếu chất lượng sửa, không chỉ đánh giá theo lượng công đã bỏ ra |
| Vòng 1 – lo1 | Nghi L-Z trên Cyclist; sửa cục bộ có cải thiện nhưng chưa xử lý hết nghi vấn lỗi hệ thống | Median base Cyclist -1,183 → -1,253 m; còn lệch +0,307 m; tổng cờ 110 → 104 | Xác minh thêm sai lệch theo class trước khi quyết định sửa hàng loạt |
| Vòng 1 – lo2 | Nghi L-XY trên Car; phép sửa cục bộ chưa giải quyết nghi vấn chính | Median dx Car vẫn +0,461 m; E3 giảm 10 → 7 nhưng E6 tăng 1 → 2 | Kiểm tra BEV, xác định cảnh báo E6 mới và đánh giá lại độ lệch tâm |
| Vòng 2 – lo6 | Nghi L-Z có hệ thống; thử dịch dz=-0,5 m cho 192 box | Hai box Car có dấu hiệu đáy cao; E2 giảm 135 → 76; ground offset Car +0,518 → +0,018 m; Cyclist +0,555 → +0,055 m | Chuyển bản sửa cho P2 xác minh độc lập, chưa Release |
| Vòng 3 – lo5 | Chưa đủ bằng chứng lỗi cả lô nhưng vẫn có lỗi riêng lẻ | Car s01f40:p10 tương đối hợp lý; Pedestrian s05f19:p31 lệch mặt đất +0,742 m và có dấu hiệu E2 | Không sửa đồng loạt; đánh giá các lỗi riêng lẻ trong QC |
| Một cảnh báo script tôi nghi là nhầm hoặc quá nhạy | L-Z trên Pedestrian lo3 | n=7, median base -1,73 m so với ref -1,46 m, lệch -0,27 m. Script dùng ngưỡng 0,25 m, kế hoạch dùng 0,3 m | Không suy rộng thành lỗi cả lô; cần xác minh trực quan |
| Một box tôi định giữ nguyên nhưng xem kỹ lại thấy cần xem xét sửa | lo5, s05f19:p31, Pedestrian | Ground offset +0,742 m, 55 điểm LiDAR; Side có điểm nằm dưới và bên phải cuboid | Đề nghị xem xét sửa riêng box, không áp dụng phép sửa cả lô |

## 2. Đóng góp cá nhân

### T1 – Đánh giá công sửa pre-label

Tôi tổng hợp và đọc báo cáo đo công sửa trên frame s01f03.

Kết quả của nhóm:

| So sánh | Công sửa |
|---|---:|
| Pre-label → bản sửa | 6,8 |
| Pre-label → Day 24 v1 | 6,5 |
| Bản sửa → Day 24 v1 | 8,6 |

Công sửa còn lại khi đối chiếu Day 24 v1 tăng từ 6,5 lên 8,6, tương đương khoảng 32,3%.

Điều này cho thấy việc sửa pre-label không mặc nhiên làm chất lượng tốt hơn. Cần sử dụng mốc đối chiếu và kiểm tra hình học thực tế.

Tôi không trực tiếp thực hiện toàn bộ thao tác sửa 10 box T1; phần này sử dụng kết quả do các thành viên trong nhóm cung cấp.

### T2 – Kế hoạch kiểm định

Tôi xây dựng `audit_plan.md` với 4 giả thuyết:

- H1 – L-Z: sai lệch độ cao có hệ thống.
- H2 – L-SIZE: kích thước cuboid bị co giãn.
- H3 – L-XY: tâm cuboid bị dịch trên mặt bằng.
- H4 – L-YAW: Cyclist bị sai hướng có hệ thống.

Các ngưỡng đề xuất:

- Độ lệch đáy và tâm: trên 0,3 m.
- Trung vị kích thước lệch trên 15% hoặc tỷ lệ ngoài Bảng 4.3 vượt 30%.
- L-YAW: lệch trên 135° so với Car gần nhất trong 8 m, tỷ lệ trên 50%.
- Class dưới 10 mẫu chỉ dùng làm tín hiệu tham khảo.

Tôi lập kế hoạch phân bổ 40 lượt mở box cho 6 lô, quy định cách chọn mẫu, điều kiện xác minh và điều kiện giữ hoặc hoàn tác phép sửa.

Kế hoạch đã được kiểm tra bằng `python -m labkit --checkpoint plan`.

### T3 – Đánh giá script

Tôi tổng hợp `script_note.md` dựa trên kết quả chạy script ban đầu gồm 516 cờ cảnh báo.

Sau khi đối chiếu mã nguồn `src/batch_checks.py`, tôi ghi nhận một số khác biệt giữa kế hoạch và ngưỡng thực thi:

- L-Z dùng ngưỡng đáy tham chiếu 0,25 m thay vì 0,3 m.
- L-SIZE cảnh báo khi tỷ lệ trong Bảng 4.3 dưới 80%, nhạy hơn ngưỡng kế hoạch.
- L-XY xét từng thành phần dx, dy thay vì độ lớn vector.
- Script sử dụng tối thiểu 5 mẫu, trong khi kế hoạch ưu tiên 10 mẫu.
- L-YAW sử dụng góc 135°, bán kính 8 m và tỷ lệ trên 50%.

Tôi nhận thấy không thể đồng nhất cảnh báo script với lỗi đã được xác nhận.

Ví dụ, Pedestrian lo3 chỉ có 7 mẫu và độ lệch đáy -0,27 m. Đây là cảnh báo hợp lệ theo ngưỡng thực thi nhưng chưa đủ bằng chứng kết luận lỗi cả lô theo kế hoạch.

### T4 – Vòng 1: Đọc báo cáo lo1 và lo2

**lo1:**

- Nghi L-Z trên Cyclist.
- Sau sửa cục bộ, tổng cờ giảm 110 → 104.
- E2 giảm 90 → 87, E6 giảm 18 → 15.
- Median base Cyclist thay đổi từ -1,183 thành -1,253 m.
- Độ lệch còn lại +0,307 m, vẫn vượt ngưỡng 0,3 m.

**lo2:**

- Nghi L-XY trên Car.
- Median dx Car vẫn +0,461 m và median dy +0,060 m.
- Tổng cờ giảm 26 → 23.
- E3 giảm 10 → 7 nhưng E6 tăng 1 → 2.

Tôi kết luận các phép sửa cục bộ có cải thiện một số chỉ số nhưng chưa đủ bằng chứng giải quyết hoàn toàn nghi vấn lỗi hệ thống.

### T4 – Vòng 2: Kiểm định và sửa lo6

Tôi trực tiếp kiểm tra 4 box trên CVAT:

| Frame | Box ID | pp_id | Class | Kết quả |
|---|---|---:|---|---|
| s01f43 | p3 | 919 | Car | Có dấu hiệu E2 qua Side/Front |
| s01f56 | p2 | 612 | Cyclist | Nghi lệch tâm hoặc kích thước; chưa xác nhận E2 |
| s01f56 | p20 | 290 | Pedestrian | Điểm thưa; chưa đủ bằng chứng xác nhận E2 |
| s03f57 | p1 | 39 | Car | Có dấu hiệu E2 qua Front |

Tôi thử dịch toàn bộ 192 box theo trục z với dz=-0,5 m bằng `scripts/fix_lot.py`.

| Chỉ số | Trước sửa | Sau sửa |
|---|---:|---:|
| E2 | 135 | 76 |
| E3 | 0 | 0 |
| E6 | 8 | 6 |
| Tổng cờ | 143 | 82 |
| Ground offset Car (m) | +0,518 | +0,018 |
| Ground offset Cyclist (m) | +0,555 | +0,055 |
| Ground offset Pedestrian (m) | +0,873 | +0,373 |

Tổng số cờ giảm 42,66%. P5 đã chạy lại và xác nhận số liệu.

Tôi không tiếp tục dịch toàn bộ lô để loại bỏ cảnh báo Pedestrian vì chỉ có 5 mẫu hợp lệ và Car, Cyclist đã đạt ngưỡng trung vị.

Bản sửa ứng viên được lưu tại `ket-qua/lo6_fixed.json`. Tôi đã bổ sung nhật ký vào `fix_log.csv` và chuyển cho P2 xác minh độc lập.

### T4 – Vòng 3: Xác minh lo5

Tôi chọn hai box khác với 4 box P5 đã kiểm tra ở vòng 2, gồm một Car không bị cảnh báo và một Pedestrian bị E2.

| Frame | Box ID | pp_id | Class | Ground offset | Điểm LiDAR | Kết quả |
|---|---|---:|---|---:|---:|---|
| s01f40 | p10 | 851 | Car | +0,136 m | 61 | Tạm OK, chưa thấy lỗi hình học rõ |
| s05f19 | p31 | 754 | Pedestrian | +0,742 m | 55 | Có dấu hiệu E2, nghi thêm lệch tâm |

Tôi giữ nhận định chưa đủ bằng chứng lỗi cả lô lo5. Tuy nhiên, kết quả cho thấy vẫn tồn tại lỗi riêng lẻ, đặc biệt ở Pedestrian.

Không đề xuất sửa đồng loạt lo5. Quyết định cuối cùng cần dựa trên QC.

### Ngân sách kiểm định cá nhân

| Lô | Vòng | Số lượt mở |
|---|---|---:|
| lo6 | v2 | 4 |
| lo5 | v3 | 2 |
| **Tổng** | | **6** |

Tôi đã gửi đầy đủ thông tin 6 lượt mở box cho P3 để tổng hợp vào `audit_log.csv`.

### T5 – Phiếu lỗi

Tôi lập `ket-qua/tickets/TK-1.md` về nghi vấn L-Z tại lo6.

Phiếu lỗi có số liệu thống kê, ví dụ cụ thể, kết quả kiểm định trực quan, tác động, nguyên nhân gốc nghi vấn và kết quả phép sửa.

Chưa xác định chắc chắn nguyên nhân gốc phát sinh từ model hay quy trình xử lý tọa độ.

### T6 – QC và quyết định

Nhận định sơ bộ của tôi:

| Lô | Nhận định |
|---|---|
| lo1 | Nghi L-Z Cyclist còn tồn tại sau sửa cục bộ |
| lo2 | Nghi L-XY Car chưa được giải quyết |
| lo3 | Chưa đủ bằng chứng lỗi cả lô; cần phân biệt cảnh báo quá nhạy |
| lo4 | Nghi L-SIZE Car và L-Z Cyclist |
| lo5 | Chưa đủ bằng chứng lỗi cả lô; có lỗi riêng lẻ |
| lo6 | Phép sửa L-Z cải thiện rõ thống kê; chờ xác minh độc lập |

Tại thời điểm lập phiếu, tôi chưa nhận đủ kết quả QC cuối cùng của 6 lô và kết quả xác minh độc lập lo6. Vì vậy, chưa ghi quyết định Release/Hold/Rework chính thức thay cho nhóm.

## 3. Quyết định thay đổi sau khi mở box – Slide 4

Ban đầu, tôi nghi lo5 không có lỗi cả lô vì thống kê Car và Cyclist tương đối bình thường.

Sau khi kiểm tra trực tiếp Pedestrian s05f19:p31, tôi nhận thấy box có độ lệch mặt đất +0,742 m, với các điểm LiDAR nằm dưới và bên phải cuboid.

Tôi thay đổi nhận định từ ưu tiên giữ nguyên lo5 sang cần xem xét xử lý các lỗi riêng lẻ và đánh giá QC trước khi Release.

Tôi vẫn không đề xuất sửa đồng loạt vì chưa đủ bằng chứng lỗi hệ thống.

Bài học: không có lỗi cả lô rõ ràng không đồng nghĩa với việc mọi box đều đúng.

## 4. Đối chiếu sau T7

Một điều tôi đổi hoặc vẫn còn phân vân:

Tôi vẫn phân vân về nguyên nhân gốc của L-Z tại lo6. Phép dịch -0,5 m cải thiện rõ rệt các chỉ số nhưng chưa chứng minh nguyên nhân nằm ở model, hiệu chuẩn hay quy trình chuyển đổi tọa độ.

Tôi cũng cần phân biệt cảnh báo L-SIZE quá nhạy với lỗi kích thước có hệ thống thực sự.

Chưa có thông tin đối chiếu đáp án T7 của Coach trong dữ liệu tôi đang sử dụng. Phần này sẽ được bổ sung khi có kết quả chính thức.

## 5. Exit ticket

### Câu 1. Lỗi cả lô khác lỗi một box thế nào? Nêu một mã L-* và một số đo đủ để người khác xác minh kết luận.

Lỗi một box là sai lệch xảy ra trên một cuboid cụ thể, chẳng hạn box ma E6 hoặc đáy box cao hơn mặt đất E2.

Lỗi cả lô là sai lệch có tính hệ thống, lặp lại trên nhiều box hoặc nhiều frame, thường có cùng kiểu sai lệch và có thể được phát hiện bằng thống kê theo class.

Ví dụ: nghi L-Z tại lo6.

Trước sửa, median ground offset của Car là +0,518 m trên 117 mẫu hợp lệ và Cyclist là +0,555 m trên 56 mẫu hợp lệ. Cả hai đều vượt ngưỡng 0,3 m.

Ngoài ra, 135/192 box bị cảnh báo E2. Hai box Car thuộc các frame s01f43 và s03f57 có dấu hiệu đáy cao qua kiểm tra trực quan.

Các số đo này cho phép người khác chạy lại `batch_checks.py` và kiểm tra các box tương ứng để xác minh nhận định. Tuy nhiên, không thể chỉ dựa vào thống kê để khẳng định tất cả box đều sai.

### Câu 2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu chỉ số trước và sau sửa, cách xác minh trên box khác.

### Câu 2. Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu chỉ số trước và sau sửa, cách xác minh trên box khác.

Tôi đánh giá phép sửa dựa trên thống kê trước–sau và kiểm định độc lập trên các box khác với mẫu đã dùng để xác định phép sửa.

Tại lo6, tôi thử dịch toàn bộ 192 box theo trục z với dz=-0,5 m.

Kết quả:

- E2 giảm từ 135 xuống 76.
- E6 giảm từ 8 xuống 6.
- E3 giữ nguyên 0.
- Tổng cờ giảm từ 143 xuống 82, tương đương 42,66%.
- Median ground offset Car giảm từ +0,518 xuống +0,018 m.
- Median ground offset Cyclist giảm từ +0,555 xuống +0,055 m.

P2 xác minh độc lập hai box Car:

- s01f56:p11: ground offset +0,476 → -0,024 m; số điểm LiDAR 1139 → 1402.
- s03f57:p12: ground offset +0,599 → +0,099 m; số điểm LiDAR 1235 → 1275.

Cả hai box đều được P2 đánh giá OK và đạt ngưỡng lệch mặt đất ±0,3 m.

Tôi quyết định giữ phép sửa vì có sự cải thiện định lượng và bằng chứng xác minh độc lập. Nếu phép sửa làm cuboid lệch khỏi vật thể, phát sinh lỗi nghiêm trọng hoặc không cải thiện hình học trên mẫu độc lập, tôi sẽ hoàn tác hoặc điều chỉnh phạm vi sửa.

Tuy nhiên, giữ phép sửa không đồng nghĩa Release. Lo6 vẫn cần QC cuối cùng do còn các cảnh báo E2 và chưa xác minh đầy đủ mọi class.

### Câu 3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?

Chọn Hold.

Kiểm tra toàn bộ 7 box đủ điều kiện, không tự tạo thêm box hoặc thay đổi phạm vi QC để đạt số lượng tối thiểu.

Ghi `qc_shortfall` trong `ket-qua/diagnosis.json`, nêu rõ lý do, ví dụ: "Còn 7 box trong bán kính 50 m sau sửa".

Ghi số lượng QC thực tế và lý do Hold trong `ket-qua/decision.md`.

Giữ quyết định Hold đến khi nộp bài theo quy định.

## 6. Sản phẩm đóng góp

- `ket-qua/audit_plan.md`
- `ket-qua/script_note.md`
- `ket-qua/tickets/TK-1.md`
- `ket-qua/lo6_fixed.json`
- Dòng sửa lo6 trong `ket-qua/fix_log.csv`
- 6 lượt kiểm định gửi P3 tổng hợp vào `audit_log.csv`
- `report/team/188_NguyenThiNgocMai.md`

## 7. Bài học cá nhân

- Không đánh đồng cờ cảnh báo với lỗi đã xác nhận.
- Không suy rộng lỗi một box thành lỗi cả lô.
- Cần phân biệt ngưỡng kế hoạch với ngưỡng thực thi.
- Phép sửa hàng loạt phải được đánh giá trước–sau và xác minh độc lập.
- Giảm số cờ không đồng nghĩa đủ điều kiện Release.
- Cần tuân thủ ngân sách kiểm định và ghi nhật ký đầy đủ để kết quả có thể tái lập.