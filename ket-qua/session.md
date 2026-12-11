# Session · Day 24 · Dây chuyền cuboid

- Mã nhóm: NhomMoiNgayMotTen
- Lớp: K5-L2
- SEED: 24
- Số thành viên: 4 (TV1, TV2, TV3, TV4), 24 frame, 6 frame mỗi phần việc
- Danh sách frame: `local/frames.txt` (không commit), theo thứ tự coach giao
- SHA256 danh sách frame: `4838794de08b5755f717e571455532b648a4f57c214f499f2506be6804b7828e`
- Lệnh tạo lịch: `python scripts/session.py local/frames.txt TV1 TV2 TV3 TV4 --out ket-qua/schedule.csv`

## Vai phụ trách

| Bí danh | Họ và tên | Mã học viên | Phần việc tác giả | Vai phụ trách |
| --- | --- | --- | --- | --- |
| TV1 | Bùi Quốc Bình | 2A202603260 | L1 | Guideline, mã lỗi và báo cáo cải thiện |
| TV2 | Phạm Võ Quang Hưng | 2A202603259 | L2 | Gom audit, snapshot, repo và labkit |
| TV3 | Nguyễn Thị Ngọc | 2A202603236 | L3 | Nghiệm thu QC 5, Gold và slide |
| TV4 | Nguyễn Công Bảo Long | 2A202603297 | L4 | Trưởng nhóm · Sprint script và cổng QC |

## Lịch chuyền vòng 1 (`schedule.csv`)

| Phần việc | Frame | T | K1 | K2 |
| --- | --- | --- | --- | --- |
| L1 | s04f16 s05f58 s02f33 s02f51 s02f25 s02f39 | TV1 | TV2 | TV3 |
| L2 | s02f26 s01f46 s02f17 s03f25 s01f06 s04f45 | TV2 | TV3 | TV4 |
| L3 | s04f59 s01f59 s01f14 s05f24 s05f11 s04f47 | TV3 | TV4 | TV1 |
| L4 | s03f35 s05f15 s01f43 s03f10 s02f20 s03f47 | TV4 | TV1 | TV2 |

Task CVAT của mỗi phần việc nằm trên máy tác giả. K1 rồi K2 sang máy đó để kiểm và xuất snapshot.

## Task CVAT

| Phần việc | Máy | Task ID | Ghi chú |
| --- | --- | --- | --- |
| L1 | TV1 | Local | Pre-label PointPillars `best_config.json` Day 14: 64 cuboid (Car 57, Cyclist 6, Pedestrian 1); r0→r1→r2 khóa `r2_L1_K2.csv` (51 cuboid: Car 49, Cyclist 2) |
| L2 | TV2 | 44 | CVAT 2.81.0 local (cổng 8081); pre-label PointPillars `best_config.json` Day 14: 71 cuboid (Car 56, Cyclist 14, Pedestrian 1); r0 xuất ra `snapshots/r0_L2.csv` |
| L3 | TV3 | 37 | CVAT 2.83.0 local (cổng 8080); pre-label PointPillars `best_config.json` Day 14: 160 cuboid (Car 116, Cyclist 36, Pedestrian 8) → `r1_L3_T.csv` 128 cuboid (Car 97, Cyclist 24, Pedestrian 6, Truck 1) |
| L4 | TV4 | 68 | CVAT 2.74.1 local (cổng 8080); pre-label PointPillars Day 14: 192 cuboid (`r0_L4.csv`); r0→r1→r2 khóa `r2_L4_K2.csv` (67 cuboid, 0 cờ `checks.py`) |

## Thay đổi lịch và quy tắc

- Vòng 2: giữ tác giả và frame, đổi chỗ K1/K2 bằng `session.py --round 2` (ghi vào `schedule_r2.csv` lúc 16:25).
- Nhóm làm từ xa: K1/K2 vòng 1 của L2 sửa trên bản CSV. Trước vòng 2, task 44 được đồng bộ đúng bằng `r1_L2_K2.csv` (xóa `10988`, cập nhật 13 hộp) để vòng 2 xuất phát từ bản v0 đã khóa.
- Cổng QC vòng 2 của L2 (`checks.py`, 7 luật): 13 cờ trên 66 hộp trong 50 m → 1 cờ sau lượt tác giả. Cờ giữ lại: `s01f46 #10949` `R_YAW_PCA` (33 điểm, lệch trục 35,6°) là cờ nhầm: soi cam01/cam03 thấy đuôi xe trắng có đèn phanh, đầu xe hướng ra xa (cùng chiều, yaw 272,5° đúng); xe bị sedan đen phía trước che nửa dưới nên ít điểm. Đã bật `occluded=1` theo `[R-N01-01]`.
- Cổng QC vòng 2 của L3 (`checks.py`, 7 luật): 7 cờ `R_DAY` trên 121 hộp trong 50 m (`r1_L3_K2`) → 0 cờ sau lượt tác giả (đặt đáy 7 hộp về `ground_z`). Theo `[R-N01-01]` soi camera đã hiệu chỉnh méo cho các hộp ít điểm: xóa 3 hộp ma (`s01f59 #5630`, `s04f47 #5650`, `#5651`), bật `occluded=1` cho 5 xe bị che; giữ `s05f24 #5722` (cột điểm thấp 0,7 m, camera thấy dáng người ngồi) và `s05f11 #5693` để K1 xem lại. `r2_L3_T.csv` 118 hộp.
