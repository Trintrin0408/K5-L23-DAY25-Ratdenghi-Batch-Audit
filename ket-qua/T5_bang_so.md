# T5 — Bảng số class × khoảng cách × lô

Đếm box trong bán kính ngang 50 m, dùng bản đã sửa nếu có (`lo<n>_fixed.json`), ngược lại `prelabel.json`. Khoảng cách = hypot(x, y).

## lo1 (fixed, 216 box)

| class | 0-10 | 10-20 | 20-30 | 30-40 | 40-50 | tổng |
|---|---:|---:|---:|---:|---:|---:|
| Car | 14 | 29 | 40 | 32 | 24 | 139 |
| Cyclist | 2 | 21 | 21 | 21 | 4 | 69 |
| Pedestrian | 0 | 2 | 2 | 3 | 1 | 8 |

## lo2 (fixed, 114 box)

| class | 0-10 | 10-20 | 20-30 | 30-40 | 40-50 | tổng |
|---|---:|---:|---:|---:|---:|---:|
| Car | 8 | 16 | 10 | 19 | 8 | 61 |
| Truck | 3 | 0 | 3 | 2 | 0 | 8 |
| Bus | 0 | 0 | 0 | 1 | 1 | 2 |
| Cyclist | 2 | 6 | 11 | 4 | 7 | 30 |
| Pedestrian | 0 | 6 | 2 | 2 | 3 | 13 |

## lo3 (fixed, 179 box)

| class | 0-10 | 10-20 | 20-30 | 30-40 | 40-50 | tổng |
|---|---:|---:|---:|---:|---:|---:|
| Car | 19 | 28 | 25 | 35 | 27 | 134 |
| Cyclist | 2 | 11 | 11 | 10 | 5 | 39 |
| Pedestrian | 0 | 1 | 2 | 1 | 2 | 6 |

## lo4 (prelabel, 170 box)

| class | 0-10 | 10-20 | 20-30 | 30-40 | 40-50 | tổng |
|---|---:|---:|---:|---:|---:|---:|
| Car | 13 | 34 | 32 | 32 | 24 | 135 |
| Cyclist | 0 | 7 | 13 | 9 | 1 | 30 |
| Pedestrian | 0 | 0 | 2 | 2 | 1 | 5 |

## lo5 (prelabel, 182 box)

| class | 0-10 | 10-20 | 20-30 | 30-40 | 40-50 | tổng |
|---|---:|---:|---:|---:|---:|---:|
| Car | 15 | 25 | 25 | 35 | 23 | 123 |
| Cyclist | 1 | 7 | 20 | 17 | 4 | 49 |
| Pedestrian | 1 | 2 | 5 | 1 | 1 | 10 |

## lo6 (fixed, 192 box)

| class | 0-10 | 10-20 | 20-30 | 30-40 | 40-50 | tổng |
|---|---:|---:|---:|---:|---:|---:|
| Car | 20 | 31 | 32 | 31 | 14 | 128 |
| Cyclist | 2 | 16 | 22 | 15 | 4 | 59 |
| Pedestrian | 0 | 1 | 2 | 2 | 0 | 5 |

## Tổng 6 lô theo class (đã gộp khoảng cách)

| class | số box |
|---|---:|
| Car | 720 |
| Truck | 8 |
| Bus | 2 |
| Cyclist | 276 |
| Pedestrian | 47 |
