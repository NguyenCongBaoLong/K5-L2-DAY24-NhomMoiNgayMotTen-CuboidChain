# Báo cáo cải thiện v1 · Nhóm NhomMoiNgayMotTen

Nguồn: `ket-qua/audit_log_r1.csv`, `ket-qua/audit_log_r2.csv` và bộ snapshot `r0_L1..L4` → `r1_L1..L4_*` → `r2_L1..L4_*`.

## Bảng tổng hợp kết quả Vòng 1 → Vòng 2 (theo công thức Rubric)

Công thức Rubric: `Tỷ lệ đạt = clamp((số vòng 2 − số vòng 1) / (mục tiêu − số vòng 1), 0, 1)`.

| Thành viên | Phần việc tác giả | Chỉ số (cùng định nghĩa & đơn vị) | Vòng 1 | Mục tiêu | Vòng 2 | Tỷ lệ đạt mục tiêu | Kết quả cụ thể (có số liệu) |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| TV1 | L1 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,73` (9/52 hộp) | `0,70` | `0,59` (3/51 hộp) | `1,00` (100%) | Không còn `E1`, `E3`, `E5`, `E6` và `0` lỗi nặng ở Vòng 2; chi phí sửa từ pre-label (`r0_L1`, 64 hộp) đến `r2_L1_K2` (51 hộp) là `13,6` (tiết kiệm `73,3%`, giữ `38`, sửa `9`, xóa `17`, thêm `4` tính cả đổi lớp/tâm `p16`) |
| TV2 | L2 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,32` (9/68 hộp) | `0,45` | `0,30` (2/67 hộp) | `1,00` (100%) | Vòng 2 K1 (TV4) chỉ bắt `2` lỗi chính `E3` (Car `10935`, `10986` dưới chuẩn dài/rộng), K2 (TV3) không bắt thêm lỗi nặng/chính nào, chỉ `6` ca `E8` nhẹ (`occluded`); `0` lỗi `E2` so với `7` ở Vòng 1. Cổng QC trên bản xuất phát `r1_L2_K2` (66 hộp trong 50 m): `13` cờ → `1` cờ sau khi dời đáy `12` hộp lệch `0,20–0,28 m` về `ground_z`; cờ còn lại `R_YAW_PCA` ở `s01f46 #10949` (33 điểm, lệch trục `35,6°`) là cờ nhầm (soi cam01/cam03: hướng cùng chiều đúng, xe bị che nửa dưới nên ít điểm), đã bật `occluded=1`. `r2_L2_T` 67 hộp; chi phí sửa `r0_L2` → `r2_L2_T` là `26,0` (tiết kiệm `61,2%`). Trên `L1` (vai K2 ở Vòng 2), TV2 bắt thêm `1` ca đáy `+0,21 m` (`s02f25 p6`, `E2`) và `1` ca `occluded=0` (`s02f39 p6`, `E8`) |
| TV3 | L3 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `1,17` (15/128 hộp) | `0,40` | [Chờ TV4 kiểm K2 `r2_L3_K2`] (K1 bắt 4/118 = `0,34`) | [Chờ chốt sau `r2_L3_K2`] | Cổng QC trên bản xuất phát `r1_L3_K2` (121 hộp trong 50 m): `7` cờ `R_DAY` → `0` cờ sau khi đặt đáy `7` hộp (3 Cyclist chìm `0,23–0,27 m`, 4 Car hở `0,20–0,26 m`) về `ground_z`; xóa `3` hộp ma (`5630`, `5650`, `5651`), bật `occluded=1` cho `5` xe (`r2_L3_T` 118 hộp). K1 (TV1) Vòng 2 kiểm `r2_L3_T` bắt thêm `4` lỗi chính (`2 E6` hộp ma `s01f59 #5622`, `#5631`; `2 E3` Car dưới chuẩn `#5607`, `#5574`) và `1 E8` (`#5686`), xuất `r2_L3_K1.csv` (`116` hộp, `0` cờ `checks.py`). Trên `L1` (vai K1 Vòng 2), TV3 bắt `1 E2` (`s02f33 p4`) và `1 E7` (`s04f16 p1`); trên `L2` (vai K2 Vòng 2), TV3 bắt `6 E8` |
| TV4 | L4 | Số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp ở bản `_T` | `0,44` (3/68 hộp) | `0,15` | `0,00` (0/67 hộp) | `1,00` (100%) | Đạt `0` lỗi nặng/chính và `0/67` cờ từ cả 7 luật `checks.py` ở bản khóa `r2_L4_K2.csv` (chỉ bổ sung `1` ca `E8` nhẹ `occluded=1` cho `s03f10 #24228`); chi phí sửa `r0_L4` (192 hộp) → `r2_L4_K2` (67 hộp) là `61,2` (tiết kiệm `8,7%`, xóa 129 hộp ma/dư từ pre-label mặc định) |

## Ba kết luận có số liệu (cập nhật đến sau `r2_L3_K1`)

1. **Giảm mạnh lỗi tồn ở bản tác giả:** Trên cả 3 phần việc đã khóa (`L1`, `L2`, `L4`), mật độ lỗi nặng/chính còn sót ở bản tác giả giảm lần lượt từ `1,73 → 0,59` (`L1`, giảm `65,9%`), `1,32 → 0,30` (`L2`, giảm `77,3%`) và `0,44 → 0,00` (`L4`, giảm `100%`) — đều đạt `100%` mục tiêu; trên `L3` sau lượt K1 đã giảm từ `1,17` (`15/128`) xuống `0,34` (`4/118`).
2. **Loại sạch lỗi nghiêm trọng từ pre-label và cổng QC:** Trên `L1` đã xóa `16/64` hộp ma (`25,0%`), sửa `3` ca ngược đầu > 90°, `1` ca sai lớp và thêm `3` xe van sót; trên `L3` đến hết `r2_L3_K1` đã xóa thêm `8` hộp ma (`5` ở K2 Vòng 1 + `3` ở T Vòng 2 + `2` ở K1 Vòng 2), thêm `1` xe buýt sót ở `28,5 m` (`#5730`) và toàn bộ bản khóa hiện có (`L1`, `L2`, `L4`, `r2_L3_K1`) đạt `0` cờ lỗi từ `checks.py`.
3. **Giá trị của kiểm hai lượt khi siết guideline v1:** Sau khi áp dụng `DX-01` (siết đáy `≤ 0,20 m`) và cổng QC `checks.py`, số lỗi `E2` tồn ở bản tác giả giảm từ `14` ca ở Vòng 1 xuống `2` ca ở Vòng 2 (`L1`), giúp tổng điểm quy trình cải thiện của 3 thành viên đã khóa đạt `3/3 = 100%` mục tiêu trước khi chốt nốt `r2_L3_K2`.

## Lưu ý

Báo cáo này là phản hồi nghề nghiệp; ô kết quả cuối của `TV3` và trung bình nhóm (`7 × trung bình tỷ lệ 4 thành viên`) sẽ chốt ngay khi `TV4` hoàn tất `r2_L3_K2.csv`.
