# Báo cáo Day 14 — Bùi Quốc Bình — 2A202603260

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202603260`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`** (tăng từ mức mặc định `0.1` lên khoảng `0.4` – `0.5`, kết hợp với `min_points` ở mức `5` – `10`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV tập A (`s01f31`, `s04f26`, `s05f01`) và kết quả đo cấu hình gốc với `ref_A.json`, số **box thừa (false positives) chiếm áp đảo hoàn toàn** so với box bị sót: cấu hình gốc sinh ra tới **90 box dự đoán** nhưng trong bán kính `50 m` chỉ có **36 vật thể thật**, khiến tôi phải **xóa tới 55 box thừa** (tốn `55 × 0.3 = 16.5` trên tổng chi phí `18.0`), trong khi chỉ phải **thêm 1 box bị sót** (`1.0` điểm) và **sửa 1 box** (`0.5` điểm cho xe tải lớn `pp_id = 18` ở `s05f01` bị gán nhầm lớp `Car`). Hầu hết 55 box thừa này nằm ở dải cây phân cách giữa đường, hàng cây vỉa hè, tường rào công trình hoặc xe hai bánh đỗ trên vỉa hè và đều có độ tin cậy `score` thấp (`0.19 – 0.45`). Do đó, tăng `score_thr` lên `0.4 – 0.5` sẽ cắt bỏ được phần lớn số box thừa phải xóa mà hầu như không làm mất các box xe thật (vốn có `score > 0.50` và nhiều điểm LiDAR), giúp tổng chi phí sửa giảm mạnh nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc (`score_thr=0.1, min_points=0`) | 55 | 1 | 1 | 18.0 |
| `best_config.json` (`score_thr=0.5, min_points=10`) | 13 | 5 | 1 | 9.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5; min_points: 0 -> 10`
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s01f31: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 0.6 (tốt nhất có thể 0.6)
    s04f26: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 2.9 (tốt nhất có thể 2.1)
    s05f01: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 5.9 (tốt nhất có thể 5.9)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Ở cả 3 lượt leave-one-out, cấu hình được chọn từ 2 frame còn lại luôn nhất quán là `{'score_thr': '0.5', 'min_points': '10'}`. Trên `s01f31` và `s05f01` (hai frame có nhiều cây xanh/dải phân cách gây nhiễu), cấu hình này đạt đúng mức chi phí tối ưu (`oracle = 0.6` và `5.9`). Tuy nhiên, trên `s04f26`, chi phí của cấu hình này là `2.9`, cao hơn mức `oracle = 2.1` (đạt tại `score_thr <= 0.4`) khoảng `0.8` điểm vì ở `s04f26` có một số phương tiện thật ở xa và người đi xe máy (`pp_id = 22`, `Cyclist`) có `score` trong khoảng `0.43 – 0.47` nên bị lọc mất khi nâng `score_thr` lên `0.5` (tăng thao tác `thêm` có trọng số phạt `1.0`). Dù vậy, tôi vẫn chọn `best_config.json` (`score_thr = 0.5, min_points = 10`) vì mức giảm chi phí trên các cảnh đường phố có dải cây xanh/vỉa hè (`s01f31` giảm từ `7.8` xuống `0.6`, `s05f01` giảm từ `8.1` xuống `5.9`) vượt xa phần chênh lệch nhỏ `0.8` trên `s04f26`, giúp tổng chi phí toàn tập A giảm `48%` (`18.0 → 9.4`).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603260/compare/s01f31.jpg)

- `scripts/pp_compare.py` báo giảm **48%** công sửa trên tập A (`18.0 → 9.4`, trong đó `s01f31: 7.8 → 0.6`, `s04f26: 2.1 → 2.9`, `s05f01: 8.1 → 5.9`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 **đúng**. Khi tăng `score_thr` từ `0.1` lên `0.5` và `min_points` từ `0` lên `10`, tổng số box thừa phải **xóa** giảm mạnh từ **55 box xuống chỉ còn 13 box** (giảm 42 box thừa, tiết kiệm `42 × 0.3 = 12.6` điểm chi phí; riêng trên `s01f31` trong ảnh so sánh trên, số box đỏ cần xóa giảm từ `26` xuống chỉ còn `2` box). Đổi lại, việc nâng ngưỡng lên `0.5` làm lọc mất thêm **4 vật thể thật** có `score` trong khoảng `0.41 – 0.49` (số box cần **thêm** tăng từ `1` lên `5`, làm tăng `4 × 1.0 = 4.0` điểm chi phí), còn số box cần **sửa** giữ nguyên là **1 box** (chiếc `Truck` ở `s05f01` có `score = 0.52` nên vẫn được giữ lại nhưng cần đổi lớp từ `Car` sang `Truck` và nới kích thước). Tổng hợp lại: tiết kiệm `12.6` điểm xóa trừ đi `4.0` điểm thêm giúp tổng chi phí giảm ròng `8.6` điểm (`18.0 → 9.4`, tương ứng giảm `48%`).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603260/frames_B.txt --config d14_2A202603260/best_config.json --gt d14_2A202603260/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|  45 |    3 |   0 |    16.5 |

- Loại box tốn công sửa nhất ở tập B:
  1. **Xét theo tổng điểm chi phí công thức (`correction_cost`):** Nhóm **box dự đoán thừa cần xóa** chiếm phần lớn chi phí (`45 box × 0.3 = 13.5 / 16.5` điểm, chủ yếu là các hộp `Cyclist` và `Car` dự đoán nhầm vào hàng cây vỉa hè ở `s01f23` [11 box], `s03f47` [6 box], `s01f47` [5 box], khung nhà chờ xe buýt ở `s02f27` và bụi cây dải phân cách).
  2. **Xét theo thời gian thao tác thực tế trên mỗi hộp trên CVAT 3D:** Các **box phương tiện cỡ lớn bị mô hình bỏ sót cần vẽ thêm mới bằng `Shape` (`3 box × 1.0 = 3.0` điểm)** tốn nhiều công sức nhất trên mỗi hộp — cụ thể là **2 chiếc `Bus`** (ở `s01f23` làn ngược chiều và `s03f31` tại trạm xe buýt màu đỏ) cùng **1 chiếc `Truck`** (xe tải ben lớn đầu xanh dương ở `s04f37`). Vì trọng số PointPillars huấn luyện trên KITTI không có lớp `Bus` và `Truck`, người gán nhãn phải tự đặt hộp `Shape` mới, đối chiếu ảnh camera để xoay đúng hướng đầu xe (`+X`) và căn chỉnh kích thước lớn (`L ≈ 7.8 – 12.7 m, W ≈ 2.5 – 3.4 m, H ≈ 3.2 – 3.5 m`) cũng như hạ đáy chạm mặt đường trên cả 3 mặt cắt `Top`, `Side`, `Front`. (Ngoài ra, một số xe van/xe con ở `s01f06`, `s02f12`, `s03f07` cũng được tinh chỉnh nhẹ kích thước và độ cao đáy trên CVAT ở mức `< 0.20 m` nên được hàm `needs_edit` tính là đã khớp chuẩn).

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  1. **Kích thước tập tune (Tập A) quá nhỏ (chỉ 3 frame):** Việc chọn cấu hình trên 3 frame dễ bị thiên lệch theo bối cảnh của 3 frame đó (ví dụ `s01f31` và `s05f01` có nhiều hàng cây vỉa hè/dải phân cách nên ưu tiên đẩy `score_thr` lên tới `0.5`, trong khi ở `s04f26` mức `0.4` mới là tối ưu theo kiểm chứng leave-one-out). Khi áp dụng sang 12 frame của Tập B, ngưỡng `score_thr = 0.5` giúp giảm mạnh số box thừa phải xóa nhưng khiến nhiều phương tiện ở xa hoặc `Cyclist`/`Pedestrian` có `score < 0.5` bị bỏ sót, đòi hỏi người gán nhãn phải vẽ bổ sung bằng tay.
  2. **Lệch miền dữ liệu và thiếu lớp giữa KITTI và VF LiDAR:** Mô hình PointPillars gốc được huấn luyện trên KITTI (LiDAR 64 tia, chỉ gán nhãn góc nhìn 90° phía trước với 3 lớp `Car`, `Pedestrian`, `Cyclist`). Khi chạy trên dữ liệu VF 360° (bằng 4 lượt xoay), mô hình hoàn toàn không được học đặc trưng hình học của **`Truck`** và **`Bus`** (chỉ dựa vào luật hậu xử lý kích thước đơn giản, nên xe tải lớn như ở `s05f01` vẫn bị dự đoán thành hộp `Car` ngắn chỉ ôm phần cabin), đồng thời dễ sinh dự đoán giả (`Cyclist`/`Car`) trên các bụi cây dải phân cách, thân cây vỉa hè, dãy xe hai bánh dựng không người lái và ngay tại gốc tọa độ `(0, 0)` của xe thu dữ liệu.
  3. **Công thức `correction_cost` chỉ là ước lượng tuyến tính cố định:** Hàm chi phí `0.3·xóa + 1.0·thêm + 0.5·sửa` trong bán kính `50 m` (và bỏ qua sai lệch ngược đầu `180°` do tính `yaw` theo chu kỳ `π`) chưa phản ánh toàn bộ thời gian thao tác thực tế trên CVAT 3D (ví dụ trên CVAT người gán nhãn vẫn phải xoay lại các hộp bị ngược đầu 180° và đối chiếu kỹ 7 góc camera).
