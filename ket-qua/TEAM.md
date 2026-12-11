# TEAM · Day 24

- Mã nhóm: NhomMoiNgayMotTen
- Lớp: K5-L2

Dùng bí danh hoặc mã vai. Điền lịch theo từng vòng. T là tác giả, K1 và K2 là hai người kiểm khác nhau.

| Bí danh | Họ và tên | Mã học viên | Phần việc tác giả |
| --- | --- | --- | :---: |
| TV1 | Bùi Quốc Bình | 2A202603260 | L1 |
| TV2 | Phạm Võ Quang Hưng | 2A202603259 | L2 |
| TV3 | Nguyễn Thị Ngọc | 2A202603236 | L3 |
| TV4 | Nguyễn Công Bảo Long | 2A202603297 | L4 |

| Phần việc | T | K1 vòng 1 | K2 vòng 1 | K1 vòng 2 | K2 vòng 2 |
| --- | --- | --- | --- | --- | --- |
| L1 | TV1 | TV2 | TV3 | TV3 | TV2 |
| L2 | TV2 | TV3 | TV4 | TV4 | TV3 |
| L3 | TV3 | TV4 | TV1 | TV1 | TV4 |
| L4 | TV4 | TV1 | TV2 | TV2 | TV1 |
| L5 nếu có | - | - | - | - | - |

| Trách nhiệm | Thành viên |
| --- | --- |
| Guideline và mã lỗi | TV1 |
| Gom audit và snapshot | TV2 |
| Sprint script | TV4 |
| Nghiệm thu QC 5 | TV3 |

Mỗi người ghi một việc đã làm và một thay đổi sẽ thử ở vòng 2. Đưa phần tự đánh giá và số liệu vào báo cáo riêng của nhóm.

- **TV1 (Bùi Quốc Bình · 2A202603260):** Đã sửa pre-label `L1` (`r0_L1.csv` 64 hộp → `r1_L1_K2.csv` 51 hộp), kiểm K2 `L3` Vòng 1 (`r1_L3_K2.csv`: 125 → 121 hộp, 10 dòng `audit_log_r1.csv`), kiểm K1 `L3` Vòng 2 (`r2_L3_K1.csv`: 118 → 116 hộp, 5 dòng `audit_log_r2.csv`: xóa 2 hộp ma `5622`/`5631`, nới 2 Car `5607`/`5574`, bật `occluded=1` `5686`), kiểm K1 `L4` Vòng 1 & K2 `L4` Vòng 2, soạn `guideline_v0.md`, `cr_form.csv` (`DX-01`..`DX-04`) và `guideline_v1.md`; vòng 2 siết đáy hộp về `≤ 0,20 m`, đối chiếu camera 7 góc cho hộp gần dải phân cách và bật `occluded=1` (`r2_L1_K2.csv` 51 hộp, 0 cờ `checks.py`).
- **TV3 (Nguyễn Thị Ngọc · 2A202603236):** Đã tạo task `L3` (Task 37), sửa pre-label (`r0_L3.csv` 160 hộp → `r1_L3_T.csv` 128 hộp: xóa 34 hộp ma/trùng sau khi đối chiếu camera đã hiệu chỉnh méo, khôi phục 1 Cyclist ~25 m, chỉnh đáy 20 hộp); làm K1 `L2` vòng 1 (`r1_L2_K1.csv`, 6 dòng audit: 4 `E2`, 1 `E4`, 1 `E6`). K2 `L2` vòng 2 (`r2_L2_K2.csv`, 6 dòng audit `E8`: bật `occluded=1` cho 6 xe bị che ≥15% sau khi soi camera, gồm `10949` bị mất cờ do K1 làm trên bản `r2_L2_T` cũ). Lượt tác giả `L3` vòng 2 (`r2_L3_T.csv`, 118 hộp): cổng QC `checks.py` 7 → 0 cờ, xóa 3 hộp ma, bật `occluded` 5 xe. Thay đổi sẽ thử ở vòng 2: chạy `checks.py` và soi camera 2 phía cho mọi hộp gần hàng cây/dải phân cách trước khi chuyền.
- **TV2 (Phạm Võ Quang Hưng · 2A202603259):** Đã tạo task `L2` (Task 44), sửa pre-label (`r0_L2.csv` 71 hộp → `r1_L2_T.csv` 68 hộp, chi phí sửa `21,0`, tiết kiệm `69,1%`); làm K1 `L1` và K2 `L4` Vòng 1 (8 dòng audit), K2 `L1` và K1 `L4` Vòng 2 (3 dòng); gom snapshot và audit. Thay đổi ở Vòng 2: chạy cổng QC `checks.py` trước khi chuyền, dời đáy `12` hộp `L2` về `≤ 0,20 m` (`13` cờ → `1` cờ, `r2_L2_T.csv`).
- **TV4 (Nguyễn Công Bảo Long · 2A202603297):** Đã tạo task `L4` (Task 68), sửa pre-label (`r0_L4.csv` 192 hộp → `r1_L4_K2.csv` 67 hộp), viết `ket-qua/checks.py` đủ 7 luật (3 starter + 4 luật mới), chạy `script_eval.py` đủ 4 phần việc cho cả 2 vòng và viết `script_report.md`; vòng 2 áp dụng cổng QC `checks.py` khóa `r2_L4_K2.csv` (67 hộp, 0 cờ), hoàn tất K1 cho `L2` (`r2_L2_K1.csv`) và K2 cho `L3` (`r2_L3_K2.csv`, khóa trọn bộ v1 `301` hộp).
