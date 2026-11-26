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

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: **Tương đối ổn định.** Khi bỏ ra từng frame, 2/3 lần (s02f30, s03f46) vẫn chọn đúng `score_thr = 0.5`; riêng khi bỏ s05f32 thì chọn `0.4 / min_points 5`. Chi phí của cấu hình chọn so với mức tốt nhất có thể chênh 0 (s02f30), 1.1 (s03f46) và 1.5 (s05f32), không lệch quá xa nên tôi đánh giá mức overfit vừa phải. Tôi vẫn chọn `score_thr = 0.5` vì cho chi phí thấp nhất trên cả 3 frame (14.5) và ở ngưỡng này `min_points` 0/5/10 cho cùng kết quả, nghĩa là cấu hình không nhạy với tham số thứ hai. Tuy vậy, 0.5 là giá trị lớn nhất trong lưới thử nên có thể ngưỡng tốt nhất thực tế còn cao hơn mà sweep chưa kiểm tra.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_103/compare/s05f32.jpg)

- `scripts/pp_compare.py` báo giảm **35%** công sửa trên tập A (22.4 → 14.5; s02f30 3.0 → 0.9, s03f46 8.3 → 7.3, s05f32 11.1 → 6.3).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Phần lớn đúng.** Tôi đoán `score_thr` khoảng 0.5 và `min_points` ảnh hưởng ít; sweep chọn đúng `score_thr = 0.5`, và ở ngưỡng này `min_points` 0, 5, 10 đều cho cùng chi phí 14.5. Về số box: số box cần xóa giảm từ 58 xuống 15 (−43 box, tiết kiệm 12.9 điểm), đổi lại số box sót tăng từ 3 lên 8 (+5 box, tốn thêm 5.0 điểm), số box sửa giữ nguyên 4. Tổng giảm 7.9 điểm (35%), đúng với đánh đổi tôi dự đoán: bỏ được nhiều box thừa score thấp nhưng mất một số xe thật score thấp. Phần tôi chưa kiểm chứng được là nhận định "đặt ngưỡng từ 0.6 trở lên là quá cao", vì lưới sweep chỉ thử tới 0.5.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_103/frames_B.txt --config d14_103/best_config.json --gt d14_103/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 36 | 14 | 0 | 24.8 |

> Ghi nhận thao tác: có hỗ trợ AI (Codex) rà và sửa nhãn tập B; đã kiểm tra lại 8 nhóm từng gắn cảnh báo. Một xe máy màu xanh sau góc hàng rào ở s04f25 chỉ thấy từ cam09, không có điểm LiDAR hỗ trợ xác định vị trí 3D nên không vẽ hộp phỏng đoán. Chi tiết quyết định nằm trong `out/job20_uncertainty_review/decisions.json`. Học viên cần kiểm tra lần cuối trước khi nộp.
- Loại box tốn công sửa nhất ở tập B: **box bị sót (phải thêm)**. 14 box sót × 1.0 = 14.0 điểm, chiếm khoảng 56% tổng chi phí 24.8, trong khi 36 box thừa chỉ tốn 10.8 điểm. Các box sót chủ yếu là vật thể nhỏ hoặc model không có lớp: Cyclist 5, Pedestrian 4, **Bus 3, Truck 1** (model KITTI không có Truck/Bus) và chỉ 1 Car; 13/14 box sót nằm trong 30 m. Box thừa chủ yếu là Car (23) và Cyclist (10), và 29/36 box thừa có score dưới 0.7, đa số nằm trên bụi cây, hàng rào hai bên đường. Tính trung bình tập B tốn khoảng 2.1 điểm/frame, thấp hơn tập A sau tune (khoảng 4.8 điểm/frame), nhưng hai tập là các frame khác nhau nên chỉ so sánh tương đối.

## 5. Giới hạn

- **Chỉ tune trên 3 frame (tập A).** Kết quả leave-one-out cho thấy cấu hình tốt nhất thay đổi khi bỏ s05f32, nên `best_config` có thể chưa tối ưu cho các frame khác; lưới thử cũng chỉ tới `score_thr = 0.5`.
- **Model KITTI không có lớp Truck/Bus.** Xe tải, xe buýt hoặc bị bỏ sót hoặc bị gán thành Car và chỉ được đổi lớp nhờ ngưỡng kích thước. Ở tập B có 4 box Truck/Bus bị sót, phải vẽ tay hoàn toàn.
- **Model nhận nhầm bụi cây, hàng rào, nhà chờ thành Car/Cyclist.** Data-VF có nhiều dải cây sát đường, khác với dữ liệu KITTI, nên dù đã nâng ngưỡng vẫn còn 36 box thừa ở tập B.
- **Chi phí là công thức quy ước (0.3 / 1.0 / 0.5), chưa phải thời gian sửa thật.** Tôi không đo thời gian thao tác trên CVAT, nên không thể kết luận chính xác pre-label tiết kiệm được bao nhiêu phút.
- **Nhãn tham chiếu do một người sửa.** `ref_A` và `ref_B` là nhãn của riêng tôi, không có người thứ hai kiểm tra chéo; một số vật thể ở xa hoặc bị che khuất (ví dụ xe sau bụi cây) khó xác định chắc chắn, nên chính nhãn tham chiếu cũng có thể có sai số.

> **Ghi chú:** Các phần nhận xét ở mục 2, 3, 4 và 5 do AI (Claude) viết để tham khảo, dựa trên số liệu chạy thực tế (`sweep.csv`, `pp_compare.py`, `ref_A.json`, `ref_B.json`). Tôi cần đọc lại và chỉnh theo hiểu biết của mình trước khi nộp.
