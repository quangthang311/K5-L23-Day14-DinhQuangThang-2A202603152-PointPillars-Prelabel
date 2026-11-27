# Báo cáo Day 14 — Đinh Quang Thắng — 2A202603152

- Mã học viên dùng với `--student`: `152`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`
- Vì sao: Trong ba frame tập A, kết quả gốc có 84 box dự đoán nhưng chỉ 45 box trong nhãn tham chiếu. Sau khi đối chiếu, tôi đo được 41 box thừa, 2 box sót và 1 box cần sửa, tổng chi phí là 14,8. Riêng việc xóa box chiếm 12,3 điểm. Quan sát ảnh BEV, nhiều box dự đoán nằm ở vị trí không có vật thể thật hoặc có điểm tin cậy không cao. Vì vậy tôi chọn tăng `score_thr`, với hy vọng giảm phần lớn box thừa và công sửa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 41 | 2 | 1 | 14,8 |
| `best_config.json` | 13 | 5 | 1 | 9,4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` được đổi từ `0.1` thành `0.4`; `min_points` giữ nguyên `0`.
- Kết quả leave-one-out:
  - `s02f26: cấu hình chọn {'score_thr': '0.3', 'min_points': '5'} → 6.8 (tốt nhất có thể 3.5)`
  - `s03f11: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 3.1 (tốt nhất có thể 3.0)`
  - `s04f26: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 2.8 (tốt nhất có thể 2.8)`
- Cấu hình này không hoàn toàn ổn định trên ba frame: leave-one-out của `s02f26` lại chọn `score_thr=0.3` và `min_points=5`, trong khi hai frame còn lại chọn `score_thr=0.4`. Tuy nhiên, tôi vẫn chọn `0.4` vì đây là cấu hình tốt nhất khi tính cả ba frame, với chi phí `9,4`, thấp hơn `5,4` điểm so với cấu hình gốc. Các cấu hình `0.3` và `0.5` đều tốn công hơn trên tập A.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_152/compare/s02f26.jpg)

- `scripts/pp_compare.py` cho kết quả giảm `36%` công sửa trên tập A, từ `14,8` xuống `9,4`.
- Dự đoán ở mục 1: **đúng**. Tập A có khá nhiều box thừa, nên tăng `score_thr` thực sự làm giảm số box xóa từ `41` còn `13`. Bên cạnh đó, số box thêm tăng từ `2` lên `5`, còn số box sửa vẫn là `1`. Dù có thêm vài box sót, tổng chi phí vẫn giảm rõ.

## 4. Tập B

Số đo chạy bằng `scripts/pp_prelabel.py` với `d14_152/frames_B.txt`, `d14_152/best_config.json` và `d14_152/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 88 | 15 | 44 | 63,4 |

- Loại box tốn công sửa nhất ở tập B là **Car**. Khi ghép với nhãn tham chiếu, Car có `59` box thừa, `2` box sót và `38` box cần sửa. Quy ra công thức chi phí, loại Car chiếm `38,7` điểm. Cyclist là `13,3`, Pedestrian `6,4`, Truck `3,0` và Bus `2,0`.

## 5. Giới hạn

- Chỉ tune trên `3` frame của tập A. Con số này quá ít nên cấu hình có thể chỉ hợp với ba frame đã chọn.
- Bộ weights KITTI không huấn luyện riêng Truck và Bus. Khi gặp xe tải hoặc xe buýt, model thường vẫn xuất ra box Car hoặc đo kích thước không đúng, nên box này dễ phải chỉnh lại.
- Chi phí `0,3 × xóa + 1 × thêm + 0,5 × sửa` là cách ước tính trong lab, không phải thời gian sửa thật trên CVAT.
