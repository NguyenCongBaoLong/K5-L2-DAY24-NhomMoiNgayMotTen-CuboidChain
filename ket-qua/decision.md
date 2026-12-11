# Quyết định lô QC 5 · Nhóm NhomMoiNgayMotTen (K5-L2)

## Quyết định: **Rework**

Căn cứ: Đã xác minh lỗi nặng trong phạm vi.

## Lô đã khóa

| Mục | Giá trị |
| --- | --- |
| Mã lô và nhóm | D24-NMNMT-v1 · NhomMoiNgayMotTen |
| Bộ snapshot v1 | `r2_L1..L4_K2.csv`, SHA256 nối chuỗi `e6b1183def5ea817…` |
| Mốc commit | `552e62c` |
| Guideline | `guideline_v1.md` (DX-01…03 đã duyệt, DX-04 chờ duyệt) |
| Tổng số frame trong lô | 24 |
| Người ký và thời điểm | TV3 Nguyễn Thị Ngọc (QA lead) · 2026-12-11 15:06 |

## Mẫu cuboid (`qc5.csv`)

| Chỉ số | Giá trị |
| --- | ---: |
| Số cuboid duy nhất đã kiểm | 60 |
| Theo phần việc | L1 15, L2 15, L3 15, L4 15 |
| Lỗi nặng / chính / nhẹ | 2 / 9 / 7 |
| Tỷ lệ lỗi chính | 9/60 = 15,0% (Wilson 95%: 8,1–26,1%) |
| Cuboid chờ phân xử (`ambiguous_pending=yes`) | 0 |
| Số cuboid ở phần việc ít mẫu nhất | 15 |
| Cuboid trong frame khó (s01f43, s01f46, s01f59, s04f16) | 18 |
| Truck/Bus · dải 30–50 m | 1 · 24 |

## Quét frame (`qc5-frames.csv`)

| Chỉ số | Giá trị |
| --- | ---: |
| Frame trong danh sách / đã quét | 8 / 8 |
| Frame có E5 đã xác minh | 3/8 |
| E5 nặng (≤30 m) / chính (30–50 m) / chờ phân xử | 3 / 4 / 0 |
| Mỗi phần việc ≥ 1 frame | Có |

## Lỗi tìm thấy trong mẫu

| qc_id | Phần việc | Frame | Hộp | Lớp | Mã | Mức | Rule | Ghi chú |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| QC010 | L1 | s04f16 | p1 | Car | E8 | nhe | R-N01-01 | Car p1 bi SUV xam phia truoc che ~40% tren cam01 nhung occluded=0; TV3 kiem |
| QC018 | L2 | s01f06 | 11001 | Truck | E3 | chinh | R-N01-05 | Truck 11001 (xe tai thung trang) w=2.64 m vuot Bang 4.3 (w<=2.60 m); TV3 kiem |
| QC019 | L2 | s01f46 | 10944 | Car | E8 | nhe | R-N01-01 | Car 10944 bi xe trang phia truoc che ~30% tren cam01 nhung occluded=0; TV3 kiem |
| QC020 | L2 | s01f46 | 10946 | Car | E8 | nhe | R-N01-01 | Car 10946 bi xe bac gan hon che phan duoi tren cam09 nhung occluded=0; TV3 kiem |
| QC031 | L3 | s01f14 | 5572 | Car | E8 | nhe | R-N01-01 | Car 5572 sau hang rao cay tren cam09: rao che nua duoi xe (>=15%) nhung occluded=0; vi tri/kich thuoc/huong khop; TV2 kiem |
| QC032 | L3 | s01f14 | 5576 | Car | E8 | nhe | R-N01-01 | Car 5576 sau hang rao cay va bi xe xanh ben canh che mot phan tren cam09 (195 diem) nhung occluded=0; TV2 kiem |
| QC033 | L3 | s01f14 | 5578 | Car | E6 | chinh | R-N01-01 | Car 5578 dat tren bui cay/cay dai phan cach: cam09 va cam05 khong thay xe nao; diem trai 2.6 m rong cao toi 2.48 m (tan cay) -> hop ma; TV2 kiem |
| QC035 | L3 | s01f59 | 5613 | Cyclist | E6 | chinh | R-N01-01 | Cyclist 5613 dat tren goc cay ven duong: cam09 chi thay cay/via he khong co nguoi; cam05 bi xe ben canh che; 327 diem cao toi 2.39 m -> hop ma; TV2 kiem |
| QC036 | L3 | s01f59 | 5729 | Cyclist | E1 | nang | R-N01-03 | Cyclist 5729 nguoi ao vang di xe may tren cam08 huong sang trai nhung dau hop (canh do) o ben phai -> nguoc 180 do; xe con bi than cay va bui che mot phan nhung occluded=0 (E8 kem theo); TV2 kiem |
| QC041 | L3 | s05f11 | 5688 | Pedestrian | E3 | chinh | R-N01-05 | Pedestrian 5688 l=0.94 m vuot Bang 4.3 (l<=0.90 m); diem LiDAR chi trai 0.42 m; huong chua chac (nguoi co the di sang trai trong khi dau hop ben phai) - can soi lai; TV2 kiem |
| QC043 | L3 | s05f11 | 5693 | Car | E3 | chinh | R-N01-05 | Car 5693 (taxi trang tren cam06) 3.69x1.64 m duoi chuan Bang 4.3 (l>=3.80; w>=1.70) va ngan hon xe thuc (~4.7 m); occluded=1 nhung xe khong bi che (E8 kem theo); huong dung; TV2 kiem |
| QC044 | L3 | s05f24 | 5703 | Car | E6 | chinh | R-N01-01 | Car 5703 dat tren hang xe dap cong cong do canh hang rao (cam07); khong co o to -> hop ma; TV2 kiem |
| QC045 | L3 | s05f24 | 5727 | Cyclist | E1 | nang | R-N01-03 | Cyclist 5727 xe may giao hang tren cam07 chay sang trai (thung hang o duoi xe ben phai) nhung dau hop (canh do) ben phai -> nguoc 180 do; diem keo dai 2.68 m sau hop (lech tam); TV2 kiem |
| QC046 | L4 | s01f43 | 24193 | Pedestrian | E3 | chinh | R-N01-05 | Pedestrian 24193 l=1.00 m vuot Bang 4.3 (l<=0.90 m); TV3 kiem |
| QC052 | L4 | s02f20 | 24213 | Car | E3 | chinh | R-N01-05 | Car 24213 3.73x1.66 m duoi chuan Bang 4.3 (l>=3.80; w>=1.70); xe bi Mercedes che tren cam01 nhung occluded=0 (E8 kem theo); TV3 kiem |
| QC054 | L4 | s03f10 | 24225 | Car | E3 | chinh | R-N01-05 | Car 24225 l=3.67 m duoi chuan Bang 4.3 (l>=3.80); xe bi Mercedes che tren cam01 nhung occluded=0 (E8 kem theo); TV3 kiem |
| QC057 | L4 | s05f15 | 24241 | Car | E8 | nhe | R-N01-01 | Car 24241 bi xe be phia truoc che >=15% tren cam01 nhung occluded=0; TV3 kiem |
| QC060 | L4 | s05f15 | 24245 | Car | E8 | nhe | R-N01-01 | Car 24245 nua duoi bi bui cay dai phan cach che tren cam09 (diem chi o phan tren; zspan 0.45 m) nhung occluded=0; TV3 kiem |

## E5 đã xác minh khi quét frame

| Mã | Phần việc | Frame | Lớp | Khoảng cách (m) | Mức | Người kiểm | Bằng chứng |
| --- | --- | --- | --- | ---: | --- | --- | --- |
| F-L3-01 | L3 | s04f47 | Car | 46.4 | chinh | TV2 | cam03: xe trang phia sau Car 5639 lech phai; LiDAR cung duoi xe 37 diem 1.6x1.3 m tai x=-3.1 y=-46.4 cao ~1.1 m; khong nam trong hop nao |
| F-L3-02 | L3 | s04f47 | Car | 46.5 | chinh | TV2 | cam03: xe trang ben trai Car 5639; LiDAR cung duoi xe 36 diem 1.5x1.3 m tai x=0.5 y=-46.6; khong nam trong hop nao |
| F-L3-03 | L3 | s04f47 | Cyclist | 39.9 | chinh | TV2 | cam01/cam03: nguoi doi mu trang di xe may sau lan can ben trai; LiDAR cum 19 diem 0.8x1.0 m tai x=13.2 y=-37.7 (than tren lo tren lan can); khong nam trong hop nao |
| F-L3-04 | L3 | s04f59 | Cyclist | 14.0 | nang | TV2 | cam06: 4 nguoi di xe dap sat hang rao chi co 2 hop (5660; 5661); LiDAR cum 152 diem 0.7x1.0 m cao 1.4 m tai x=13.9 y=-0.9 nam ngay truoc 5660; khong nam trong hop nao |
| F-L3-05 | L3 | s04f59 | Cyclist | 14.9 | nang | TV2 | cam06: nguoi di xe dap giua 5660 va 5661; LiDAR cum 150 diem 0.5x1.05 m cao 1.5 m tai x=14.5 y=-3.5; khong nam trong hop nao |
| F-L4-01 | L4 | s03f35 | Pedestrian | 13.0 | nang | TV3 | cam09: nguoi deo balo cam dung sau xe trang 24231 canh bac via he; LiDAR cum ~130 diem 0.8x0.8 m tai x=-8.4 y=9.9 cao 1.71 m; khong nam trong hop nao |
| F-L4-02 | L4 | s03f35 | Cyclist | 36.3 | chinh | TV3 | cam01: nguoi di xe dap ao trang mep phai duong ngang tam Mercedes 24232; LiDAR cum 28 diem 0.8x1.2 m tai x=-7.2 y=-35.8 tach khoi cot den x=-8.8 |

## Việc tiếp theo

Bộ v1 (`r2_*_K2.csv`) giữ nguyên làm căn cứ cho QC 5 và Gold; lượt Rework trả về tác giả từng phần việc, sau đó K1/K2 kiểm lại và rút mẫu QC 5 mới:

- **L1** (1 ca): E8 `s04f16 #p1`
- **L2** (3 ca): E3 `s01f06 #11001`; E8 `s01f46 #10944`; E8 `s01f46 #10946`
- **L3** (14 ca): E8 `s01f14 #5572`; E8 `s01f14 #5576`; E6 `s01f14 #5578`; E6 `s01f59 #5613`; E1 `s01f59 #5729`; E3 `s05f11 #5688`; E3 `s05f11 #5693`; E6 `s05f24 #5703`; E1 `s05f24 #5727`; E5 thêm hộp Car `s04f47` (46.4 m); E5 thêm hộp Car `s04f47` (46.5 m); E5 thêm hộp Cyclist `s04f47` (39.9 m); E5 thêm hộp Cyclist `s04f59` (14.0 m); E5 thêm hộp Cyclist `s04f59` (14.9 m)
- **L4** (7 ca): E3 `s01f43 #24193`; E3 `s02f20 #24213`; E3 `s03f10 #24225`; E8 `s05f15 #24241`; E8 `s05f15 #24245`; E5 thêm hộp Pedestrian `s03f35` (13.0 m); E5 thêm hộp Cyclist `s03f35` (36.3 m)

- Vì lỗi E5 nặng và E1 nặng nằm ngoài tầm luật LiDAR, bổ sung bước quét camera 4 phía cho mọi frame (không chỉ frame trong danh sách) trước khi chuyền lại.

## Cách lấy mẫu

- Seed `24` (`session.md`), bốc ngẫu nhiên phân tầng theo phần việc: ≥ 6 hộp frame khó, ≥ 1 Truck/Bus, ≥ 2 hộp dải 30–50 m và ≥ 1 Pedestrian/Cyclist mỗi phần việc, bù ngẫu nhiên tới 15 hộp/phần việc.
- Frame khó: coach không công bố danh sách riêng, nhóm chọn frame dày hộp nhất trong 50 m của mỗi phần việc (`s04f16` 16 hộp, `s01f46` 18, `s01f59` 26, `s01f43` 20).
- Người chấm: TV3 chấm `L1`, `L2`, `L4` (45 hộp, 6 frame); TV2 chấm `L3` (15 hộp, 2 frame) — không ai chấm phần việc mình làm tác giả.
- Danh sách quét E5: mỗi phần việc 1 frame thưa nhất trong 50 m + 1 frame bốc ngẫu nhiên cùng seed.
- Bằng chứng: LiDAR (điểm trong hộp, khe đáy so `ground_z`) và camera đã hiệu chỉnh méo trên máy local; không đưa ảnh VF/CVAT/BEV lên fork.
