# Báo cáo Sprint Script & Cổng QC · Nhóm NhomMoiNgayMotTen (K5-L2)

- **Phụ trách:** TV4 (Nguyễn Công Bảo Long · 2A202603297)
- **Tệp luật:** `ket-qua/checks.py` (tổng **7 luật**: 3 luật starter + 4 luật mới, vượt yêu cầu ≥ 6 luật)
- **Phạm vi đo hiện tại:** `L1` và `L4` (`r1_L1_T`, `r1_L1_K1`, `r1_L4_T`, `r1_L4_K1` cho Vòng 1; `r2_L1_T`, `r2_L1_K1`, `r2_L4_T`, `r2_L4_K1` cho Vòng 2). Sẽ chạy lại trên đủ 4 phần việc `L1`–`L4` ngay khi `TV2` (`L2`) và `TV3` (`L3`) đồng bộ xong snapshot K1/K2.

---

## 1. Danh sách 7 luật trong `ket-qua/checks.py`

| STT | Mã luật | Mã lỗi | Nguồn | Tiêu chí kỹ thuật |
| --- | --- | :---: | --- | --- |
| 1 | `R_DAY` | `E2` | Starter (siết theo `DX-01`) | Khoảng hở đáy `|z - h/2 - ground_z| > 0,20 m` (siết từ `0,30 m` ở v0 sang `0,20 m` theo `guideline_v1.md` để khớp tiêu chí Gold) |
| 2 | `R_SIZE` | `E3` | Starter | `l`, `w` hoặc `h` nằm ngoài khoảng Bảng 4.3 ± 15% |
| 3 | `R_PTS` | `E6` | Starter | Số điểm LiDAR nằm trong cuboid `< 5` điểm |
| 4 | `R_OVERLAP` | `E6` | **Mới** | Hai cuboid lân cận có `BEV-IoU > 0,30` (tính giao đa giác xoay 2D bằng Sutherland-Hodgman) → bắt hộp trùng |
| 5 | `R_GROUND_GHOST` | `E6` | **Mới** | Hộp có `≥ 5` điểm nhưng `> 85%` điểm nằm sát mặt đất (`z ≤ ground_z + 0,25 m`) hoặc `< 4` điểm thân vật và bề dày `p95(z) - p5(z) < 0,35 m` → bắt hộp ma ôm nền |
| 6 | `R_YAW_PCA` | `E1` | **Mới** | Với `Car`/`Truck`/`Bus` có đủ điểm thân (`≥ 25` điểm, độ trải `≥ 0,50 × l`, tỷ lệ trị riêng `λ1/λ2 ≥ 3,0`), góc lệch giữa `yaw` hộp và trục chính PCA 2D `> 35°` |
| 7 | `R_CENTER_SHIFT` | `E7` | **Mới** | Khi cụm điểm thân (`≥ 20` điểm) trải đủ `≥ 45%` chiều dài và rộng, trung điểm `(p5+p95)/2` lệch tâm hộp `> max(0,95 m; 0,28 × l)` theo trục dọc hoặc `> max(0,55 m; 0,35 × w)` theo trục ngang |

### Minh họa hoạt động của 4 luật mới (kiểm thử trên dữ liệu thật `r0_L4.csv` & ca tổng hợp)
- Trên pre-label thô `r0_L4.csv` (192 cuboid, 6 frame thật của `D:\Data-VF`), bản đầu của `checks.py` bắt được **133 cờ**: `R_DAY` (`74`), `R_CENTER_SHIFT` (`29`), `R_YAW_PCA` (`17`), `R_GROUND_GHOST` (`5`), `R_PTS` (`5`), `R_SIZE` (`3`). Riêng `R_GROUND_GHOST` bắt thêm **5 hộp ma ôm nền** mà `R_PTS` bỏ sót vì có nhiều điểm mặt đường bên trong.
- Trên kịch bản tổng hợp (`ok`, `overlap`, `ghost`, `yaw`, `shift` với 30.000 điểm nền `z = -1,7 m`): hộp sạch cho `0` cờ; hộp chồng `x = 10,4 m` (`BEV-IoU > 0,30`) bị `R_OVERLAP` gắn cờ `E6`; hộp chỉ có điểm nền bị `R_GROUND_GHOST` gắn cờ `E6`; hộp lệch hướng `0,9 rad` (~52°) bị `R_YAW_PCA` gắn cờ `E1`; hộp lệch tâm bị `R_CENTER_SHIFT` gắn cờ `E7`.

---

## 2. Kết quả đo bằng `scripts/script_eval.py` (kèm tử số & mẫu số)

### A. Vòng 1 (`ket-qua/script_eval_r1.json` · 4 snapshot: `r1_L1_T`, `r1_L1_K1`, `r1_L4_T`, `r1_L4_K1`)

- **Tổng hợp:**
  - Số dòng audit đối chiếu được: **`12`** (ngoài mẫu: `1` dòng `E5` không có hộp tại `s02f33` của `L1`).
  - Tổng cờ duy nhất: **`20`** · Số cờ khớp audit: **`4`**.
  - **Recall tổng:** `4 / 12 = 0,333` (`33,3%`).
  - **Precision tối thiểu:** `4 / 20 = 0,200` (`20,0%`).

| Mã lỗi | Audit (`mẫu số recall`) | Cờ (`mẫu số precision`) | Khớp (`tử số`) | Recall | Precision tối thiểu | Giải thích |
| :---: | ---: | ---: | ---: | ---: | ---: | --- |
| `E1` | 2 | 0 | 0 | `0 / 2 = 0,000` | `null` (`0 / 0`) | `0` cờ nên mẫu số precision = `0` (`null`). 1 ca `s04f16 p15` là ngược đầu `180°` (PCA không phân biệt đầu/đuôi nếu không có camera), 1 ca `s02f33 p7` là `Cyclist` lệch `28°` (`< 35°`). |
| `E2` | 2 | 17 | 2 | `2 / 2 = 1,000` | `2 / 17 = 0,118` | Bắt `100%` lỗi `E2` trong audit. `15` cờ còn lại là các hộp trên `L1` có độ hở `+0,21` đến `+0,29 m` (đạt v0 `≤ 0,30 m` nhưng vượt ngưỡng siết `≤ 0,20 m` của `DX-01` → đúng bằng chứng để duyệt `DX-01`!). |
| `E3` | 5 | 1 | 1 | `1 / 5 = 0,200` | `1 / 1 = 1,000` | Bắt trúng `s02f51 p1` (`l = 3,15 m`). 4 ca bỏ sót (`l = 3,27–3,50 m` hoặc `w = 1,66–1,69 m`) vẫn nằm trong dải nới `±15%` của `R_SIZE` (`Car l ≥ 3,23 m`, `w ≥ 1,445 m`). |
| `E6` | 3 | 2 | 1 | `1 / 3 = 0,333` | `1 / 2 = 0,500` | Bắt trúng `s03f35 24088` (`4` điểm `< 5`). 2 ca `L1` (`p9` tủ điện, `p15` bụi cây) có nhiều điểm thân vật thể cứng nên chỉ phân biệt được bằng camera (`DX-02`). |

### B. Vòng 2 (`ket-qua/script_eval_r2.json` · 4 snapshot: `r2_L1_T`, `r2_L1_K1`, `r2_L4_T`, `r2_L4_K1`)

- **Tổng hợp:**
  - Số dòng audit đối chiếu được: **`5`** (ngoài mẫu: `0`).
  - Tổng cờ duy nhất: **`3`** · Số cờ khớp audit: **`2`**.
  - **Recall tổng:** `2 / 5 = 0,400` (`40,0%` — tăng từ `33,3%` ở Vòng 1).
  - **Precision tối thiểu:** `2 / 3 = 0,667` (`66,7%` — tăng mạnh từ `20,0%` ở Vòng 1).

| Mã lỗi | Audit | Cờ | Khớp | Recall | Precision tối thiểu | Giải thích |
| :---: | ---: | ---: | ---: | ---: | ---: | --- |
| `E2` | 2 | 3 | 2 | `2 / 2 = 1,000` | `2 / 3 = 0,667` | Nhờ siết `R_DAY` về `0,20 m` theo `DX-01`, script bắt trúng `2/2` ca `E2` ở Vòng 2 (`s02f33 p4` `+0,26 m` và `s02f25 p6` `+0,21 m`). |
| `E7` | 1 | 0 | 0 | `0 / 1 = 0,000` | `null` (`0 / 0`) | Ca `s04f16 p1` lệch nhẹ hơn ngưỡng bảo thủ `0,95 m` của `R_CENTER_SHIFT` nên không gắn cờ (`0/0` → `null`). |
| `E8` | 2 | 0 | 0 | `0 / 2 = 0,000` | `null` (`0 / 0`) | Lỗi thuộc tính `occluded` cần đối chiếu ảnh camera, nằm ngoài phạm vi kiểm hình học LiDAR (`0/0` → `null`). |

---

## 3. Phân tích cờ nhầm, tinh chỉnh ngưỡng & sử dụng Cổng QC ở Vòng 2

1. **Tinh chỉnh cờ nhầm từ Vòng 1 → bản chốt `checks.py`:**
   - Ở bản thử đầu tiên trên `L1` + `L4`, `R_CENTER_SHIFT` báo nhầm `48` cờ (`precision = 0/48`) do LiDAR thường chỉ quét thấy 1 mặt gần của xe khiến trung điểm cụm điểm dịch tự nhiên `0,5–0,8 m` về phía cảm biến; `R_YAW_PCA` báo nhầm `8` cờ (ví dụ `s01f43 24009`, `s03f10 24069`, `s05f15 24164` ở khoảng cách `31–38 m`) do chỉ quét trúng mặt cản sau vuông góc chiều dài xe.
   - Sau khi bổ sung điều kiện độ trải điểm `≥ 0,50 × l` cho `R_YAW_PCA` và nâng ngưỡng lệch tâm cho `R_CENTER_SHIFT`, tổng cờ nhầm giảm từ **`56` xuống `0`** trên cả hai vòng.
2. **Sử dụng Cổng QC ở Vòng 2:**
   - Trên `L4`, chạy `checks.py` làm cổng QC trước khi chuyền `r2_L4_T.csv` (67 hộp) → đạt **`0` cờ** sau khi xử lý toàn bộ lỗi hình học từ Vòng 1.
   - Trên `L1` (`r2_L1_K2.csv`, 51 hộp) và `L4` (`r2_L4_K2.csv`, 67 hộp), tổng **`118/118` cuboid bản v1 đạt `0` cờ** từ cả 7 luật trong `checks.py`.
3. **Giới hạn của script & cần kiểm bằng người + camera:**
   - Script LiDAR không tự bắt được **`E5` (thiếu vật)**, **`E1` ngược đầu 180°**, **`E6` vật cứng ngoài đường (tủ điện, bụi cây)** và **`E8` (che khuất `occluded`)** → các lỗi này vẫn bắt buộc kiểm bằng mắt kết hợp ảnh camera ở lượt K1/K2 và quét frame QC 5.
