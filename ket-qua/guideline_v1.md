# Guideline v1 · Nhóm NhomMoiNgayMotTen (K5-L2)

- **Phạm vi & hệ trục:** Giữ nguyên phạm vi bán kính ngang ≤ 50 m cho 5 lớp `Car`, `Truck`, `Bus`, `Cyclist`, `Pedestrian`; trục `+x` trái, `+y` sau, `+z` lên; `yaw` (rad) từ `+x` ngược chiều kim đồng hồ.
- **Quy tắc áp dụng cho Vòng 2:**
  1. **`[R-N01-01]` Che khuất & hộp ma (`E6`, `E8`) — đã cập nhật theo `DX-02`:** Mọi hộp `Pedestrian`/`Cyclist`/`Car` gần dải phân cách hoặc vỉa hè bắt buộc kiểm chéo trên camera tương ứng để loại hộp ma (tủ điện, bụi cây, nhà chờ) trước khi lưu; bật `occluded=1` khi vật bị che ≥ 15%.
  2. **`[R-N01-02]` Thưa điểm & thiếu vật (`E5`, `E6`):** Giữ ngưỡng ≥ 5 điểm LiDAR (hoặc thấy rõ trên camera) trong ≤ 50 m; thiếu vật ≤ 30 m là `E5` nặng, `(30, 50]` m là `E5` chính.
  3. **`[R-N01-03]` Hướng đầu xe (`E1`) — đã cập nhật theo `DX-03`:** Với xe ở làn đối diện (`x > 2 m`) hoặc xe phía sau bị che khuất (`y > 20 m`), bắt buộc soi cả hai phía camera (`cam05/06` hoặc `cam09`) trước khi chốt `yaw`; lệch > 90° là `E1` nặng, 30°–90° là `E1` chính.
  4. **`[R-N01-04]` Đáy chạm đường & tâm hộp (`E2`, `E7`) — đã cập nhật theo `DX-01`:** Siết khoảng hở đáy `|bot - ground_z| ≤ 0,20 m` ở view bên cho mọi hộp có mặt đường cục bộ rõ (thay cho ngưỡng `0,30 m` ở v0); tâm hộp bám khít cụm điểm (`BEV-IoU ≥ 0,70`).
  5. **`[R-N01-05]` Kích thước & ranh giới lớp (`E3`, `E4`):** Giữ quy tắc Bảng 4.3 của v0 (`Car` `3,8–5,3 × 1,7–2,1 × 1,4–2,1 m`, `Truck` `2,0–16,0 × 1,5–2,6 × 0,8–4,1 m`, `Bus` `10,0–18,5 × 2,5–3,1 × 3,0–3,5 m`, `Cyclist` `1,6–3,5 × 0,5–1,5 × 1,4–2,0 m`, `Pedestrian` `0,3–0,9 × 0,3–0,9 × 0,9–1,95 m`). Đề xuất `DX-04` đang `cho_duyet` nên chưa áp dụng siết ±5% trong v1.

## Changelog v0 → v1

| Mã đề xuất | Trạng thái | Thay đổi áp dụng trong v1 |
| --- | --- | --- |
| `DX-01` | `da_duyet` | Siết `[R-N01-04]` ngưỡng đáy hộp từ `≤ 0,30 m` xuống `≤ 0,20 m` để khớp tiêu chí Gold. |
| `DX-02` | `da_duyet` | Bổ sung bước bắt buộc kiểm camera cho hộp gần dải phân cách/vỉa hè trong `[R-N01-01]`. |
| `DX-03` | `da_duyet` | Bổ sung quy trình soi camera 2 phía cho xe đối diện (`x > 2 m`) và xe bị che phía sau (`y > 20 m`) trong `[R-N01-03]`. |
| `DX-04` | `cho_duyet` | Chưa áp dụng vào v1; giữ nguyên ngưỡng kích thước của v0 theo quy định mục 8.4. |
