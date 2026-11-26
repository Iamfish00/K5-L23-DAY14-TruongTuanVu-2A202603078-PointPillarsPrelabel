# Báo cáo Day 14 — Trương Tuấn Vũ — 2A202603078

- Mã học viên dùng với `--student`: `078`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` từ `0.1` lên `0.3`, giữ `min_points=0`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Cấu hình gốc có 87 hộp thừa, 1 vật thể bị sót và 5 hộp cần sửa; riêng xóa hộp thừa chiếm 26.1 trong tổng chi phí 29.6. 
## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 87 | 1 | 5 | 29.6 |
| `best_config.json` | 18 | 4 | 5 | 11.9 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5`; các tham số khác giữ nguyên, trong đó `min_points=0`. Trong lưới đã thử, `min_points=0,5,10` cùng đạt chi phí `11.9` khi `score_thr=0.5`; chưa có bằng chứng mức `0` tốt hơn hai mức còn lại.
- Kết quả leave-one-out (tái tính từ `sweep.csv` theo cách chọn của `scripts/pp_sweep.py`):

  ```text
  s01f53: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.5 (tốt nhất có thể 6.4)
  s03f43: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.0 (tốt nhất có thể 2.0)
  s05f35: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.4 (tốt nhất có thể 3.4)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cả ba lượt leave-one-out đều chọn `score_thr=0.5, min_points=0`. Chi phí trên frame giữ lại bằng mức tốt nhất ở hai lượt và cao hơn `0.1` ở lượt `s01f53`. Cấu hình này có chi phí thấp nhất trong lưới trên toàn bộ tập A và được dùng cho tập B. Kết quả trên ba frame chỉ cho thấy sự ổn định trong phạm vi tập A, chưa đủ để khẳng định cho dữ liệu khác.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_078/compare/s05f35.jpg)

- Chi phí trên tập A giảm từ `29.6` xuống `11.9`, tương đương `59.8%` (làm tròn thành `60%` theo cách hiển thị của `scripts/pp_compare.py`). Riêng ảnh `s05f35`, số hộp xóa giảm từ `37` xuống `8`, số thêm vẫn là `0`, số sửa vẫn là `2`; chi phí giảm từ `12.1` xuống `3.4`.
- Đối chiếu dự đoán ở mục 1: Hướng tăng `score_thr` giúp giảm chi phí, nhưng giá trị dự đoán `0.3` chưa phải mức tốt nhất trong lưới. Với `score_thr=0.3, min_points=0`, chi phí là `23.4`; cấu hình được chọn dùng `score_thr=0.5` đạt `11.9`. So với cấu hình gốc, số hộp xóa giảm từ `87` xuống `18`, số thêm tăng từ `1` lên `4`, số sửa giữ nguyên `5`. Phần giảm chi phí xóa là `69 × 0.3 = 20.7`, lớn hơn phần tăng chi phí thêm là `3 × 1.0 = 3.0`; tổng chi phí giảm `17.7`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_078/frames_B.txt --config d14_078/best_config.json --gt d14_078/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 54 | 4 | 12 | 26.2 |

- Loại box tốn công sửa nhất ở tập B: Theo trọng số của lab, hộp thừa đóng góp nhiều nhất: `54 × 0.3 = 16.2`, so với thêm `4.0` và sửa `6.0`. Theo class, Car đóng góp nhiều nhất với `39` hộp xóa, `1` hộp thêm và `12` hộp sửa, tương ứng chi phí `18.7`. Đây là chi phí theo công thức, không phải thời gian thao tác thực tế. Nhãn tham chiếu tập B có đủ `12` frame, tổng `99` hộp trong phạm vi chấm.

## 5. Giới hạn

- Tập A chỉ có ba frame; cấu hình được chọn trong lưới `score_thr=0.1–0.5` và `min_points=0,5,10`. Kết quả chưa chứng minh tối ưu ngoài lưới này hoặc trên các cảnh khác.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là đại lượng quy ước; bài chưa đo thời gian sửa thực tế nên không quy đổi mức giảm chi phí thành số giờ tiết kiệm.
- Model KITTI gốc chỉ nhận diện Car, Cyclist và Pedestrian; Truck/Bus phụ thuộc luật đổi lớp theo kích thước và kiểm tra thủ công. Dữ liệu VF khác miền huấn luyện nên vẫn cần rà vật thể bị sót và sai lớp.
- `ref_A.json` và `ref_B.json` là nhãn tự sửa trên CVAT, không phải bộ ground truth độc lập. Các số đo phản ánh sự khác biệt với bộ nhãn này trong phạm vi 50 m.
