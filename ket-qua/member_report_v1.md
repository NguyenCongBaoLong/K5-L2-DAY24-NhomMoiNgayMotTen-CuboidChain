# Báo cáo cải thiện v1 · Nhóm NhomMoiNgayMotTen

Nguồn: `ket-qua/audit_log_r1.csv`, `ket-qua/audit_log_r2.csv` và bộ snapshot `r0_L1..L4` → `r1_L1..L4_*` → `r2_L1..L4_*`.

## Bảng tổng hợp kết quả Vòng 1 → Vòng 2 (theo công thức Rubric)

Công thức Rubric: `Tỷ lệ đạt = clamp((số vòng 2 − số vòng 1) / (mục tiêu − số vòng 1), 0, 1)`.

| Thành viên | Phần việc tác giả | Chỉ số (cùng định nghĩa & đơn vị) | Vòng 1 | Mục tiêu | Vòng 2 | Tỷ lệ đạt mục tiêu | Kết quả cụ thể (có số liệu) |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| TV1 | L1 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,73` (9/52 hộp) | `0,70` | `0,59` (3/51 hộp) | `1,00` (100%) | Không còn `E1`, `E3`, `E5`, `E6` và `0` lỗi nặng ở Vòng 2; chi phí sửa từ pre-label (`r0_L1`, 64 hộp) đến `r2_L1_K2` (51 hộp) là `13,6` (tiết kiệm `73,3%`, giữ `38`, sửa `9`, xóa `17`, thêm `4` tính cả đổi lớp/tâm `p16`) |
| TV2 | L2 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,32` (9/68 hộp) | `0,45` | `0,30` (2/67 hộp) | `1,00` (100%) | Vòng 2 K1 (TV4) chỉ bắt `2` lỗi chính `E3` (Car `10935`, `10986` dưới chuẩn dài/rộng), K2 (TV3) không bắt thêm lỗi nặng/chính nào, chỉ `6` ca `E8` nhẹ (`occluded`); `0` lỗi `E2` so với `7` ở Vòng 1. Cổng QC trên bản xuất phát `r1_L2_K2` (66 hộp trong 50 m): `13` cờ → `1` cờ sau khi dời đáy `12` hộp lệch `0,20–0,28 m` về `ground_z`; cờ còn lại `R_YAW_PCA` ở `s01f46 #10949` (33 điểm, lệch trục `35,6°`) là cờ nhầm (soi cam01/cam03: hướng cùng chiều đúng, xe bị che nửa dưới nên ít điểm), đã bật `occluded=1`. `r2_L2_T` 67 hộp; chi phí sửa `r0_L2` → `r2_L2_T` là `26,0` (tiết kiệm `61,2%`). Trên `L1` (vai K2 ở Vòng 2), TV2 bắt thêm `1` ca đáy `+0,21 m` (`s02f25 p6`, `E2`) và `1` ca `occluded=0` (`s02f39 p6`, `E8`) |
| TV3 | L3 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,17` (15/128 hộp) | `0,40` | `0,34` (4/118 hộp) | `1,00` (100%) | Cổng QC trên bản xuất phát `r1_L3_K2` (121 hộp trong 50 m): `7` cờ `R_DAY` → `0` cờ sau khi đặt đáy `7` hộp về `ground_z`; xóa `3` hộp ma (`5630`, `5650`, `5651`), bật `occluded=1` cho `5` xe (`r2_L3_T` 118 hộp). K1 (TV1) bắt `4` lỗi chính (`2 E6` `#5622`, `#5631`; `2 E3` `#5607`, `#5574`) + `1 E8` (`#5686`); K2 (TV4) không bắt thêm lỗi nặng/chính nào, bổ sung `1 E8` (`s05f11 #5693`, `26` điểm), khóa `r2_L3_K2.csv` (`116` hộp, `0` cờ `checks.py`). Trên `L1` (K1 Vòng 2), TV3 bắt `1 E2`, `1 E7`; trên `L2` (K2 Vòng 2), TV3 bắt `6 E8` |
| TV4 | L4 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `0,44` (3/68 hộp) | `0,15` | `0,00` (0/67 hộp) | `1,00` (100%) | Đạt `0` lỗi nặng/chính và `0/67` cờ từ cả 7 luật `checks.py` ở bản khóa `r2_L4_K2.csv` (chỉ bổ sung `1` ca `E8` nhẹ `occluded=1` cho `s03f10 #24228`); chi phí sửa `r0_L4` (192 hộp) → `r2_L4_K2` (67 hộp) là `61,2` (tiết kiệm `8,7%`, xóa 129 hộp ma/dư từ pre-label mặc định) |

## Ba kết luận có số liệu (chốt toàn nhóm 4 phần việc `L1`–`L4` · bộ v1 `301` cuboid)

1. **Cả 4/4 thành viên đạt `100%` mục tiêu cải thiện (`7,0 / 7,0` điểm theo Rubric):** Mật độ lỗi nặng/chính (`E1`–`E7`) còn sót ở bản tác giả giảm trên mọi phần việc: `L1` từ `1,73 → 0,59` (giảm `65,9%`), `L2` từ `1,32 → 0,30` (giảm `77,3%`), `L3` từ `1,17 → 0,34` (giảm `70,9%`) và `L4` từ `0,44 → 0,00` (giảm `100%`). Tổng lỗi nặng/chính toàn nhóm giảm từ `36 / 316` hộp (`1,14 lỗi/10 hộp`) xuống `9 / 303` hộp (`0,30 lỗi/10 hộp`, giảm `73,9%`).
2. **Loại sạch lỗi nghiêm trọng từ pre-label và cổng QC trên toàn bộ `301` hộp khóa v1:** Trên bộ khóa v1 (`r2_L1_K2` `51`, `r2_L2_K2` `67`, `r2_L3_K2` `116`, `r2_L4_K2` `67`), toàn bộ `301 / 301` hộp đạt `0` cờ từ 3 luật starter (`R_DAY ≤ 0,20 m`, `R_SIZE`, `R_PTS`), `0` lỗi nặng (`E1 > 90°`, `E4` an toàn, `E5` nặng).
3. **Giá trị của kiểm hai lượt khi siết guideline v1 (`DX-01`..`DX-03`):** Sau khi áp dụng `DX-01` (siết đáy `≤ 0,20 m`) và chạy cổng QC `checks.py` trước khi chuyền, số lỗi `E2` tồn ở bản tác giả giảm từ `14` ca ở Vòng 1 xuống chỉ còn `2` ca ở Vòng 2 (`L1`), tổng cờ của `checks.py` giảm `94,2%` (`86 → 5` cờ) và không phát sinh lỗi do người kiểm gây thêm (`0` ca `nguon_loi=K1` ở Vòng 2 so với `1` ca ở Vòng 1).

## Lưu ý

Báo cáo này là phản hồi nghề nghiệp; toàn bộ 4 phần việc `L1`–`L4` đã khóa bộ v1 (`301` cuboid) sẵn sàng cho nghiệm thu QC 5 và đối chiếu Gold.
