# TEAM · Day 25

- Mã nhóm: 01
- Lớp: L2

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| 188 | Nguyễn Thị Ngọc Mai | P1 | Phụ trách hướng dẫn; máy giữ task lo1, lo2 |
| 125 | Lê Trung Sang | P2 | Phụ trách script; máy giữ task lo3 |
| 120 | Nguyễn Anh Tiến | P3 | Phụ trách nhật ký; máy giữ task lo4 |
| 077 | Lương Hoàng Bảo Trân | P4 | Phụ trách QC; máy giữ task lo5 |
| 164 | Vũ Tuyết Trinh | P5 | Nhắc giờ, đổi vòng, tên tệp, slide; máy giữ task lo6 |

Cột MSSV ghi 3 số cuối vì `labkit` chỉ nhận MSSV toàn chữ số. MSSV đầy đủ: Mai 2A202603188 · Sang 2A202603125 · Tiến 2A202603120 · Trân 2A202603077 · Trinh 2A202603164.

## Chia vòng

**Nhóm 3 người**

| Vòng | P1 | P2 | P3 |
| --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5, lo6 |
| 2 · Mở box và sửa | lo5, lo6 | lo1, lo2 | lo3, lo4 |
| 3 · Xác minh sau sửa | lo3, lo4 | lo5, lo6 | lo1, lo2 |

**Nhóm 4 người**

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

**Nhóm 5 người**

| Vòng | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3 | lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3 | lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3 | lo4 |

| Vai trò | Thành viên |
| --- | --- |
| Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc | P1 · Mai |
| Phụ trách script: `batch_checks.py`, `fix_lot.py` | P2 · Sang |
| Phụ trách nhật ký: nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi | P3 · Tiến |
| Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` | P4 · Trân |
| Thành viên thứ 5: nhắc giờ, đổi vòng, tên tệp, slide | P5 · Trinh |

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
