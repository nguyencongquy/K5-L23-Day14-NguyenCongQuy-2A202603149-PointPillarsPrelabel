# Báo cáo Day 14 — Nguyễn Công Quý — 2A202603149

- Mã học viên dùng với `--student` là `2A202603149`.
- `seed_tag` trong `frames_A.txt` là `393590736f`.

## 1. Dự đoán trước sweep (bước 5b)

Dự đoán tăng `score_thr` từ 0.1 lên 0.3 và giữ `min_points=0` sẽ giảm chi phí sửa trên tập A. Trên BEV của `s02f41`, nhiều hộp Car và Cyclist nằm sát dải cây bên kia đường. Ảnh camera cho thấy nhiều hộp phủ cây, bụi hoặc lan can. Ở `s05f24` cũng có hộp Car phủ dãy xe đạp đỗ. Các vật thể tĩnh này vẫn có thể tạo nhiều điểm LiDAR nên chỉ tăng `min_points` khó lọc hết.

Ngưỡng 0.3 có thể bỏ bớt hộp thừa có độ tin cậy thấp, nhưng cũng có thể lọc mất người hoặc xe hai bánh khó nhận ra. Một hộp phải thêm có chi phí 1.0, cao hơn chi phí 0.3 để xóa một hộp thừa, nên dự đoán chọn mức tăng vừa phải.
