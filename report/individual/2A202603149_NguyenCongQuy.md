# Báo cáo Day 14 — Nguyễn Công Quý — 2A202603149

- Mã học viên dùng với `--student` là `2A202603149`.
- `seed_tag` trong `frames_A.txt` là `393590736f`.

## 1. Dự đoán trước sweep (bước 5b)

Dự đoán tăng `score_thr` từ 0.1 lên 0.3 và giữ `min_points=0` sẽ giảm chi phí sửa trên tập A. Trên BEV của `s02f41`, nhiều hộp Car và Cyclist nằm sát dải cây bên kia đường. Ảnh camera cho thấy nhiều hộp phủ cây, bụi hoặc lan can. Ở `s05f24` cũng có hộp Car phủ dãy xe đạp đỗ. Các vật thể tĩnh này vẫn có thể tạo nhiều điểm LiDAR nên chỉ tăng `min_points` khó lọc hết.

Ngưỡng 0.3 có thể bỏ bớt hộp thừa có độ tin cậy thấp, nhưng cũng có thể lọc mất người hoặc xe hai bánh khó nhận ra. Một hộp phải thêm có chi phí 1.0, cao hơn chi phí 0.3 để xóa một hộp thừa, nên dự đoán chọn mức tăng vừa phải.

## 2. Tập A và chọn cấu hình

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 60 | 9 | 0 | 27,0 |
| `best_config.json` | 13 | 19 | 0 | 22,9 |

Sweep thử 15 tổ hợp trên 3 frame. So với cấu hình gốc, `score_thr` tăng từ 0.1 lên 0.5 và `min_points` tăng từ 0 lên 5. Mức 5 và 10 điểm cho cùng chi phí 22,9 với `score_thr=0.5`. File `best_config.json` dùng mức 5, là ngưỡng lọc ít nghiêm ngặt hơn trong hai phương án đồng hạng.

Leave-one-out, chọn cấu hình từ hai frame còn lại rồi đo trên frame bị giữ lại:

| Frame giữ lại | `score_thr` | `min_points` | Chi phí đo được | Chi phí thấp nhất riêng frame |
|---|---:|---:|---:|---:|
| `s02f41` | 0.3 | 10 | 8,3 | 4,5 |
| `s03f21` | 0.5 | 5 | 7,2 | 6,6 |
| `s05f24` | 0.5 | 5 | 11,2 | 8,8 |

Cấu hình được chọn thay đổi khi bỏ `s02f41`. Trên `s05f24`, cấu hình tốt nhất theo tổng còn làm chi phí tăng từ 9,4 lên 11,2. Cấu hình 0.5 và 5 vẫn được dùng cho tập B vì đạt chi phí tổng thấp nhất trong lưới thử trên A.

## 3. So sánh trước và sau

![So sánh cấu hình gốc và cấu hình đã chọn trên s02f41](../../d14_2A202603149/compare/s02f41.jpg)

Dự đoán đúng về chiều thay đổi. Tổ hợp `score_thr=0.3`, `min_points=0` giảm chi phí từ 27,0 xuống 24,7 (49 hộp xóa, 10 hộp thêm). Tổ hợp tốt nhất trong sweep dùng ngưỡng cao hơn và lọc thêm theo số điểm. `pp_compare.py` báo giảm 15% trên tập A, tương ứng 27,0 xuống 22,9. Số hộp xóa giảm 47, tiết kiệm 14,1 điểm chi phí. Số hộp thêm tăng 10, bù lại 10 điểm. Số hộp sửa theo tiêu chí ghép của script giữ ở 0.

## 4. Tập B

Đo bằng `pp_prelabel.py` với `best_config.json` và `ref_B.json` đã xuất từ CVAT. Kết quả đủ 12 frame, với 147 hộp dự đoán, 135 hộp tham chiếu và 107 cặp ghép.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 40 | 28 | 1 | 40,5 |

Theo chi phí quy về từng lớp, Cyclist tốn nhiều nhất (13 xóa, 10 thêm, 1 sửa, tổng 14,4 điểm). Car có nhiều hộp phải xóa nhất (27 hộp) và tổng chi phí 14,1 điểm. Tập B cần bổ sung 7 hộp Bus. Chẳng hạn ở `s02f01`, các dự đoán Car nằm trên thân xe buýt sát bên trái và phải được gom lại thành nhãn Bus cho cả xe. Ở `s03f49`, hộp Pedestrian khớp vị trí người đang lái xe máy nên được đổi thành Cyclist và chỉnh kích thước.

## 5. Giới hạn

- Tập A chỉ có 3 frame. Kết quả leave-one-out và chi phí tăng trên riêng `s05f24` cho thấy cấu hình phụ thuộc cảnh.
- PointPillars huấn luyện trên KITTI không có lớp Bus hay Truck riêng. Quy tắc kích thước không thể khôi phục một xe khi dự đoán chỉ bắt được các mảnh rời trên thân xe.
- Chi phí là tổng trọng số thao tác theo công thức của lab. Số đo này không quy đổi thành thời gian sửa thực tế.
- `LOW_VISIBILITY` ở `s02f16`, góc cam09 về phía vỉa hè. Hai người chồng hình lên nhau trong ảnh, phần điểm LiDAR phía thân hai người quá thưa để đặt hai cuboid đáng tin cậy.
