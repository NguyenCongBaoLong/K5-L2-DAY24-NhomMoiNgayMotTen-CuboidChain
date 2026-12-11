# Báo cáo điểm yếu v0 · Nhóm NhomMoiNgayMotTen

Nguồn: `ket-qua/audit_log_r1.csv` (hiện có 13 dòng của `L1` và `L4`; các phần `L2`–`L3` đang chờ thành viên đồng bộ đầy đủ snapshot K1/K2 và nhật ký).

## Bảng 1 · Mã lỗi × tác giả (trên dữ liệu hiện có tại Vòng 1)

| Tác giả | Phần việc | Số hộp sau T (`r1_T`) | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng (T + PL sót) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| TV1 | L1 | 52 | 2 | 2 | 2 | 0 | 1 | 2 | 0 | 0 | 9 | Ngoài ra có 1 ca `E3` do `K1` gây ra (`s02f51 p1`), tổng `audit_log_r1.csv` của L1 = 10 dòng |
| TV2 | L2 | 68 | 0 | 7 | 0 | 1 | 0 | 1 | 0 | 0 | 9 | `r0_L2.csv` (71 hộp) → `r1_L2_T` (68) → `r1_L2_K2` (67). 7 `E2` đáy lệch `0,31–0,44 m` (5 từ PL, 2 do T: `11007`, `11004`), 1 `E4` van chở người gán Truck (`10999`, T), 1 `E6` hộp ma bụi cây (`10988`, PL); 0 dòng `nguon_loi=K1` |
| TV3 | L3 | - | - | - | - | - | - | - | - | - | - | Chờ đồng bộ snapshot và audit từ TV3 |
| TV4 | L4 | 68 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 3 | `r0_L4.csv` (192 hộp) → `r1_L4_T` (68 hộp) → `r1_L4_K2` (67 hộp); K2 bắt 1 `E6` (`24088`, 4 điểm) và 2 `E3` (`24009`, `24169` ngắn hơn chuẩn Car) |

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm (K1 bỏ, K2 mới bắt ở Vòng 1)

| Người kiểm K1 | Phần việc kiểm | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt | Gây thêm (`nguon_loi=K1`) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TV2 | L1 | 0 | 0 | 2 | 0 | 1 | 1 | 0 | 0 | 4 | 1 (`s02f51 p1`, `E3`) |
| TV3 | L2 | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 0 |
| TV4 | L3 | - | - | - | - | - | - | - | - | - | - |
| TV1 | L4 | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 3 | 0 |

## Mỗi người một điểm yếu, một hành động và mục tiêu Vòng 2

| Thành viên | Điểm yếu (có số liệu Vòng 1) | Hành động đo được ở Vòng 2 | Chỉ số & mục tiêu Vòng 2 (cùng đơn vị) |
| --- | --- | --- | --- |
| TV1 | Trên `L1` (`r1_L1_T`, 52 hộp), còn sót 9 lỗi nặng/chính (`1,73 lỗi/10 hộp`: 2 `E1`, 2 `E2`, 2 `E3`, 1 `E5`, 2 `E6`), và trong `r1_L1_K2` còn 4 hộp sát ngưỡng đáy `+0,21` đến `+0,27 m` | Hạ đáy mọi hộp về `≤ 0,20 m` ở view bên, soi camera sau (`cam09`) tìm vật khuất và kiểm ranh giới kích thước Bảng 4.3 trước khi xuất `_T` | Giảm số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp của `L1` từ `1,73` xuống `≤ 0,70` (giảm ≥ 59%) |
| TV2 | Trên `L2` (`r1_L2_T`, 68 hộp), còn sót 9 lỗi chính (`1,32 lỗi/10 hộp`), trong đó `E2` chiếm 7/9 (đáy lệch `0,31–0,44 m`, 5 ca để lọt từ PL); khi làm K1 `L1` còn để lọt 4 lỗi và gây thêm 1 `E3` | Trước khi xuất `_T`, chạy `checks.py` (`R_DAY` ngưỡng `0,20 m` theo `DX-01`) và dời cả hộp cho đáy chạm `ground_z` ở view bên; soi kính hông trên camera cho mọi xe van trước khi chốt Car/Truck | Giảm số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp của `L2` từ `1,32` xuống `≤ 0,45` (giảm ≥ 66%) |
| TV3 | [Chờ số liệu từ `L3` và `L2`] | Kiểm kỹ `E5` phía sau xe khuất và `E6` gần dải phân cách khi giữ vai K1 của `L1` ở Vòng 2 | [Chốt trước vòng 2 trên cùng đơn vị lỗi/10 hộp] |
| TV4 | Trên `L4` (`r1_L4_T`, 68 hộp), còn sót 3 lỗi chính (`0,44 lỗi/10 hộp`: 2 `E3` kích thước Car dưới `3,80 m` và 1 `E6` ít điểm ở `41 m`) | Tích hợp 7 luật (gồm siết đáy `≤ 0,20 m` theo `DX-01`, `R_OVERLAP`, `R_GROUND_GHOST`, `R_YAW_PCA`, `R_CENTER_SHIFT`) vào `checks.py` làm cổng QC trước khi chuyền Vòng 2 | Giảm số lỗi nặng/chính (`E1`–`E7`) còn sót trên 10 hộp của `L4` từ `0,44` xuống `≤ 0,15` (giảm ≥ 66%) |

## Lỗi lặp lại → Đề xuất đổi quy tắc đã gửi (`cr_form.csv`)

| Mã lỗi | Số lần ở L1 Vòng 1 | Quy tắc liên quan | Mã đề xuất đổi quy tắc |
| --- | ---: | --- | --- |
| `E2` (và ca sát ngưỡng 0,21–0,27 m) | 2 (+4 ca sát ngưỡng) | `R-N01-04` | `DX-01` (`da_duyet`) |
| `E6` (hộp ma dải phân cách/vỉa hè) | 2 sót sau T (16 từ PL) | `R-N01-01` | `DX-02` (`da_duyet`) |
| `E1` / `E5` (xe đối diện, xe khuất sau) | 2 `E1` + 1 `E5` | `R-N01-03` | `DX-03` (`da_duyet`) |
| `E3` (sai kích thước Car) | 3 (2 PL + 1 K1) | `R-N01-05` | `DX-04` (`cho_duyet`) |

## Lưu ý

Báo cáo này là phản hồi nghề nghiệp theo quy trình, không dùng để xếp hạng thành viên.
