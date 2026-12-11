# Đối chiếu Gold · Nhóm NhomMoiNgayMotTen (K5-L2)

- **Phụ trách:** TV3 (Nguyễn Thị Ngọc · 2A202603236)
- **Bộ chấm:** `snapshots/r2_L1..L4_K2.csv` (bản nhãn v1, 301 cuboid: Car 238, Cyclist 48, Pedestrian 9, Truck 4, Bus 2), khóa ở commit `552e62c`; cùng bộ đã dùng cho QC 5 (`decision.md` = **Rework**).
- Chỉ ghi lại số từ bảng Coach chiếu; không lưu dữ liệu Gold trong repo.

> **TRẠNG THÁI: CHỜ SỐ COACH CHIẾU.** Các ô `[chờ]` điền đúng số trên bảng Coach chiếu ở T8 (F1 theo lớp, ca ngược đầu, sai đáy, sai kích thước, chuyển tiếp T → K1 → K2).

## 1. F1 theo lớp (ghép đúng lớp, BEV-IoU ≥ 0,50)

| Lớp | Hộp v1 | Hộp Gold | TP | FP | FN | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Car | 238 | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] |
| Truck | 4 | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] |
| Bus | 2 | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] |
| Pedestrian | 9 | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] |
| Cyclist | 48 | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] | [chờ] |
| **F1 có trọng số** | 301 | [chờ] | | | | | | [chờ] |

## 2. Hình học

| Chỉ số | Gold (Coach chiếu) | Dự báo từ QC 5 (60 hộp mẫu) |
| --- | --- | --- |
| Ca ngược đầu (lệch > 90°) | [chờ] | `2/60` hộp mẫu (`s01f59 #5729`, `s05f24 #5727`, cùng là Cyclist xe máy ở `L3`) |
| Sai đáy (`|bot − ground_z| > 0,20 m`) | [chờ] | `0/60` (cổng `checks.py` `R_DAY` đưa cả 4 phần việc về `0` cờ ở vòng 2) |
| Sai kích thước | [chờ] | `6/60` hộp lệch Bảng 4.3 (`E3`: 4 Car/Truck, 2 Pedestrian) |
| Thiếu vật (FN) | [chờ] | `7` vật chưa có hộp trên `8` frame quét (3 ở ≤ 30 m) |

## 3. Chuyển tiếp qua các lượt (Coach so T → K1, K1 → K2)

| Cặp lượt | Bắt thật (sai → đúng) | Gây thêm (đúng → sai) | Bỏ lọt (sai → sai) |
| --- | ---: | ---: | ---: |
| T → K1 | [chờ] | [chờ] | [chờ] |
| K1 → K2 | [chờ] | [chờ] | [chờ] |

## 4. Ba nhận xét có số

1. **Lỗi còn sót sau v1 (theo QC 5, chờ Gold xác nhận):** E5 thiếu vật là lỗi sót nặng nhất: `7` vật trên `3/8` frame quét, trong đó `3` vật ở ≤ 30 m (Pedestrian `13,0 m` ở `s03f35`, 2 Cyclist `14,0–14,9 m` ở `s04f59`). Cả `7` đều không nằm trong luật nào của `checks.py` vì script chỉ kiểm hộp đã có. Gold: [chờ số FN theo lớp].
2. **Ca cả 3 lượt giữ nguyên nhưng vẫn sai:** `s01f59 #5729` (Cyclist ở `L3`) giữ nguyên `yaw = 1,0956 rad` qua cả `6` snapshot (`r1_L3_T/K1/K2`, `r2_L3_T/K1/K2`) với `0` dòng audit, nhưng QC 5 thấy ngược đầu `180°` (E1 nặng): đồng thuận không phải là đúng. Gold: [chờ xác nhận ca này và số ca tương tự].
3. **Pre-label sai mà cả nhóm không sửa:** Pre-label PointPillars có `487` hộp, nhóm xóa `209` (`43%`) nhưng chỉ thêm `23`. QC 5 vẫn thấy `3/60` hộp ma (E6) ở `L3` và `7/60` hộp `occluded=0` dù xe bị che (E8), đều để nguyên từ pre-label. Gold: [chờ số FP còn lại theo lớp].
