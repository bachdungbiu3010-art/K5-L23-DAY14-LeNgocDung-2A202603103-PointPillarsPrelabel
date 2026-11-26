# Báo cáo Day 14 — Le Ngoc Dung — 2A202603103


- Mã học viên dùng với `--student`: `103`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`**, tăng từ 0.1 lên khoảng **0.5** (dự đoán khoảng 0.4–0.5 là tốt nhất). `min_points` tôi đoán ảnh hưởng ít, giữ ở **0 hoặc 5** là đủ.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box **thừa nhiều hơn hẳn box sót**. Baseline xóa 58, thêm 3, sửa 4 (chi phí 22.4), riêng phần xóa đã chiếm 17.4. Khi sửa tay tôi thấy phần lớn box thừa nằm trên bụi cây, hàng rào, gốc cây và nhà chờ xe buýt hai bên đường, và đa số có score thấp (khoảng 0.2–0.4). Còn xe thật thì phần lớn có score trên 0.8. Nên tăng `score_thr` sẽ bỏ được nhiều box thừa. Tuy vậy, vẫn có vài xe thật score chỉ khoảng 0.3–0.5, và mỗi xe bị lọc mất sẽ thành box sót, tốn 1.0, đắt hơn 3 lần một box thừa (0.3). Vì vậy tôi không đặt ngưỡng quá cao (0.6 trở lên), chọn khoảng 0.5 để cân bằng. Với `min_points`, nhiều box thừa trên bụi cây lại có rất nhiều điểm (có box hơn 600 điểm), còn xe thật ở xa 40–48 m lại ít điểm, nên lọc theo số điểm không giúp nhiều và có thể làm mất xe ở xa.

> **Ghi chú:** Phần dự đoán ở mục 1 do AI (Claude) viết để tham khảo, dựa trên số liệu baseline và nhãn `ref_A` tôi đã sửa tay. Nội dung được viết trước khi chạy `scripts/pp_sweep.py`.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 58 | 3 | 4 | 22.4 |
| `best_config.json` | 15 | 8 | 4 | 14.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr`: 0.1 → 0.5 (`min_points` giữ 0)
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

```
s02f30: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 0.9 (tốt nhất có thể 0.9)
s03f46: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.3 (tốt nhất có thể 6.2)
s05f32: cấu hình chọn {'score_thr': '0.4', 'min_points': '5'} → 7.8 (tốt nhất có thể 6.3)
```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_103/compare/s05f32.jpg)

- `scripts/pp_compare.py` báo giảm **35%** công sửa trên tập A (22.4 → 14.5; s02f30 3.0 → 0.9, s03f46 8.3 → 7.3, s05f32 11.1 → 6.3).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_103/frames_B.txt --config d14_103/best_config.json --gt d14_103/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 36 | 14 | 0 | 24.8 |

> Ghi nhận thao tác: có hỗ trợ AI (Codex) rà và sửa nhãn tập B; đã kiểm tra lại 8 nhóm từng gắn cảnh báo. Một xe máy màu xanh sau góc hàng rào ở s04f25 chỉ thấy từ cam09, không có điểm LiDAR hỗ trợ xác định vị trí 3D nên không vẽ hộp phỏng đoán. Chi tiết quyết định nằm trong `out/job20_uncertainty_review/decisions.json`. Học viên cần kiểm tra lần cuối trước khi nộp.
- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
