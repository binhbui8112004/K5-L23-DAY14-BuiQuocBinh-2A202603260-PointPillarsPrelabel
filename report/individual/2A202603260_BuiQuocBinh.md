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
| Gốc                |     |      |     |         |
| `best_config.json` |     |      |     |         |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603260/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603260/frames_B.txt --config d14_2A202603260/best_config.json --gt d14_2A202603260/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
|     |      |     |         |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
