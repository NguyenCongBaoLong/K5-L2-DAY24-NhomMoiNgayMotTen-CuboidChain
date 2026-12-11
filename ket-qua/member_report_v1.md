# Báo cáo cải thiện v1 · Nhóm NhomMoiNgayMotTen

Nguồn: `ket-qua/audit_log_r1.csv`, `ket-qua/audit_log_r2.csv` và bộ snapshot `r0_L1/L4` → `r1_L1/L4_*` → `r2_L1/L4_*`.

## Bảng tổng hợp kết quả Vòng 1 → Vòng 2 (theo công thức Rubric)

Công thức Rubric: `Tỷ lệ đạt = clamp((số vòng 2 − số vòng 1) / (mục tiêu − số vòng 1), 0, 1)`.

| Thành viên | Phần việc tác giả | Chỉ số (cùng định nghĩa & đơn vị) | Vòng 1 | Mục tiêu | Vòng 2 | Tỷ lệ đạt mục tiêu | Kết quả cụ thể (có số liệu) |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| TV1 | L1 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,73` (9/52 hộp) | `0,70` | `0,59` (3/51 hộp) | `1,00` (100%) | Không còn `E1`, `E3`, `E5`, `E6` và `0` lỗi nặng ở Vòng 2; chi phí sửa từ pre-label (`r0_L1`, 64 hộp) đến `r2_L1_K2` (51 hộp) là `13,6` (tiết kiệm `73,3%`, giữ `38`, sửa `9`, xóa `17`, thêm `4` tính cả đổi lớp/tâm `p16`) |
| TV2 | L2 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,32` (9/68 hộp) | `0,45` | `0,30` (2/67 hộp) | `1,00` (100%) | Vòng 2 K1 (TV4) chỉ bắt `2` lỗi chính `E3` (Car `10935`, `10986` dưới chuẩn dài/rộng), K2 (TV3) không bắt thêm lỗi nặng/chính nào, chỉ `6` ca `E8` nhẹ (`occluded`); `0` lỗi `E2` so với `7` ở Vòng 1. Cổng QC trên bản xuất phát `r1_L2_K2` (66 hộp trong 50 m): `13` cờ → `1` cờ sau khi dời đáy `12` hộp lệch `0,20–0,28 m` về `ground_z`; cờ còn lại `R_YAW_PCA` ở `s01f46 #10949` (33 điểm, lệch trục `35,6°`) là cờ nhầm (soi cam01/cam03: hướng cùng chiều đúng, xe bị che nửa dưới nên ít điểm), đã bật `occluded=1`. `r2_L2_T` 67 hộp; chi phí sửa `r0_L2` → `r2_L2_T` là `26,0` (tiết kiệm `61,2%`). Trên `L1` (vai K2 ở Vòng 2), TV2 bắt thêm `1` ca đáy `+0,21 m` (`s02f25 p6`, `E2`) và `1` ca `occluded=0` (`s02f39 p6`, `E8`) |
| TV3 | L3 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,17` (15/128 hộp) | `0,40` | [Chờ K1 (TV1) và K2 (TV4) Vòng 2 kiểm `r2_L3_T`] | - | Cổng QC trên bản xuất phát `r1_L3_K2` (121 hộp trong 50 m): `7` cờ `R_DAY` → `0` cờ sau khi đặt đáy `7` hộp (3 Cyclist chìm `0,23–0,27 m`, 4 Car hở `0,20–0,26 m`) về `ground_z`; soi camera thêm và xóa `3` hộp ma (`s01f59 #5630` bãi xe đạp, `s04f47 #5650` cọc rào, `#5651` hàng rào vàng), bật `occluded=1` cho `5` xe bị xe trước che (`5573`, `5589`, `5616`, `5620`, `5704`); `r2_L3_T` 118 hộp. Trên `L1` (vai K1 ở Vòng 2), TV3 bắt `1` ca đáy `+0,26 m` (`s02f33 p4`, `E2`) và `1` ca lệch tâm (`s04f16 p1`, `E7`) |
| TV4 | L4 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `0,44` (3/68 hộp) | `0,15` | `0,00` (0/67 hộp) | `1,00` (100%) | Đạt `0` lỗi nặng/chính và `0/67` cờ từ cả 7 luật `checks.py` ở bản khóa `r2_L4_K2.csv` (chỉ bổ sung `1` ca `E8` nhẹ `occluded=1` cho `s03f10 #24228`); chi phí sửa `r0_L4` (192 hộp) → `r2_L4_K2` (67 hộp) là `61,2` (tiết kiệm `8,7%`, xóa 129 hộp ma/dư từ pre-label mặc định) |

## Ba kết luận có số liệu (trên phần đã hoàn tất `L1`)

1. **Giảm mạnh lỗi tồn ở bản tác giả:** Trên phần việc `L1`, lỗi mức nặng/chính còn sót ở bản tác giả giảm từ `9/52` hộp (`1,73 lỗi/10 hộp`, gồm `2 E1`, `2 E2`, `2 E3`, `1 E5`, `2 E6`) xuống còn `3/51` hộp (`0,59 lỗi/10 hộp`, gồm `2 E2` nhẹ ở `+0,21–0,26 m` và `1 E7`) ở Vòng 2 — giảm `65,9%` mật độ lỗi và đạt `100%` mục tiêu đề ra của `TV1`.
2. **Loại sạch lỗi nghiêm trọng từ pre-label:** Toàn bộ `16/64` hộp ma (`E6`, chiếm `25,0%` pre-label), `3` ca ngược đầu > 90° (`s04f16 #p7`, `#p15`; `s02f25 #p12`), `1` ca sai lớp `Car → Cyclist` (`s04f16 #p16`) và `3` xe van bị bỏ sót (`s05f58 #a1` ở `23,8 m`; `s02f33 #a1` và `s02f39 #a1` ở `32,3 m`) đã được xử lý triệt để; bản khóa `r2_L1_K2.csv` (`51` hộp) đạt `0/51` cờ từ `checks_starter.py` và `100%` hộp có `|bot - ground_z| ≤ 0,20 m`.
3. **Giá trị của kiểm hai lượt khi siết guideline v1:** Sau khi áp dụng `DX-01` (siết đáy `≤ 0,20 m`), hai lượt kiểm Vòng 2 trên `L1` phát hiện thêm `4` điểm tinh chỉnh (`2 E2`, `1 E7`, `1 E8`) mà không phát sinh thêm lỗi do người kiểm gây ra (`0` dòng `nguon_loi=K1` ở Vòng 2 so với `1` ca ở Vòng 1).

## Lưu ý

Báo cáo này là phản hồi nghề nghiệp; các ô của `TV2`–`TV4` sẽ được điền đầy đủ ngay khi các bạn hoàn tất và đồng bộ snapshot cùng nhật ký của `L2`–`L4`.
