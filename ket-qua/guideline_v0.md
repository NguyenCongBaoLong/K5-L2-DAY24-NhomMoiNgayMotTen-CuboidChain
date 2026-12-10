# Guideline v0 · Nhóm NhomMoiNgayMotTen (K5-L2)

- **Phạm vi & hệ trục:** 5 lớp `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`; kiểm trong bán kính ngang ≤ 50 m theo tâm `(x, y)`. Trục `+x` sang trái, `+y` ra sau, `+z` lên trên; `yaw` (rad) tính từ `+x` ngược chiều kim đồng hồ (`-y` đi tới ≈ `4.71 rad`, `+y` đối diện ≈ `1.57 rad`).
- **Quy tắc đo được (≥ 5 Rule ID):**
  1. **`[R-N01-01]` Che khuất & hộp ma (`E6`, `E8`):** Bật `occluded=1` khi vật bị che ≥ 15% diện tích trên camera/LiDAR. Xóa ngay hộp không gắn với cụm điểm vật thật (bụi cây, dải phân cách, tủ điện, nhà chờ) sau khi đối chiếu camera.
  2. **`[R-N01-02]` Thưa điểm & thiếu vật (`E5`, `E6`):** Mọi đối tượng thuộc 5 lớp trong ≤ 50 m có ≥ 5 điểm LiDAR (hoặc thấy rõ trên camera) đều phải có cuboid; thiếu vật ở ≤ 30 m ghi `E5` nặng, trong `(30, 50]` m ghi `E5` chính.
  3. **`[R-N01-03]` Hướng đầu xe (`E1`):** Xác định đầu/đuôi bằng đèn pha/đèn hậu trên camera (`cam01/03` phía trước, `cam05–08` hai bên, `cam09` phía sau). Lệch `yaw` > 90° là `E1` nặng (ngược đầu); lệch 30°–90° là `E1` chính.
  4. **`[R-N01-04]` Đáy chạm đường & tâm hộp (`E2`, `E7`):** Dùng view bên để chỉnh đáy `z - h/2` cách mặt đường cục bộ `≤ 0,30 m`. Tâm hộp khớp cụm điểm LiDAR, tránh lệch tâm > 0,30 m (`E7`, hay BEV-IoU < 0,70).
  5. **`[R-N01-05]` Kích thước & ranh giới lớp (`E3`, `E4`):** Kích thước `(l, w, h)` phải nằm trong Bảng 4.3 (±15% tối đa theo script): `Car` (`l: 3,8–5,3; w: 1,7–2,1; h: 1,4–2,1 m`, gồm sedan/SUV/MPV/van chở người); `Truck` (`l: 2,0–16,0; w: 1,5–2,6; h: 0,8–4,1 m`, có thùng hàng hoặc `l > 5,3 m, h > 2,4 m`); `Bus` (`10,0–18,5 × 2,5–3,1 × 3,0–3,5 m`); `Cyclist` (`1,6–3,5 × 0,5–1,5 × 1,4–2,0 m`, gộp cả người + xe 2 bánh); `Pedestrian` (`0,3–0,9 × 0,3–0,9 × 0,9–1,95 m`).
- **Bảng mã lỗi chốt:** Dùng `E1`–`E8` chuẩn (không thêm mã riêng); mọi dòng audit phải ghi rõ `[Rule ID]`, `ma_loi`, `muc` (`nang`/`chinh`/`nhe`), `nguon_loi` (`T`/`K1`/`PL`) và số liệu bằng chứng.
