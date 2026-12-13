# Biên bản kiểm chéo nhóm 04n

## Phase 1 · Đối chiếu các frame chung

Nhóm đã xử lý 31 bất đồng do `tools/ghep.py` phát hiện tại frame 4, 9 và 15. Năm dòng ở frame 10–14 ghi nhận việc thống nhất lớp của cùng một xe theo [quyết định 8](QUYET_DINH.md). Ghép lại được 288 cuboid trên 25 frame, còn 0 bất đồng theo script.

Bảng ghi kết quả đối chiếu bằng công cụ và các thay đổi đã áp dụng vào bản làm việc. Việc kiểm tra trực quan toàn bộ từng khúc cần được thành viên xác nhận riêng.

| Phase | Người kiểm → chủ khúc | Frame | Vật và tâm (x, y) m | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | Đối chiếu bằng script → Đức | 4 | Pedestrian (13.196, -7.444) | Kích thước (m) 0.626 × 0.741 × 1.966 | Đã sửa thành 0.850 × 0.650 × 1.840 |
| 1 | Đối chiếu bằng script → Đức | 4 | Pedestrian (13.127, -6.027) | Kích thước (m) 0.993 × 0.752 × 1.924 | Đã sửa thành 0.790 × 0.660 × 1.840 |
| 1 | Đối chiếu bằng script → Đức | 4 | Pedestrian (13.211, -6.83) | Kích thước (m) 0.946 × 0.724 × 1.901 | Đã sửa thành 0.810 × 0.620 × 1.840 |
| 1 | Đối chiếu bằng script → Đức | 4 | Pedestrian (12.655, -8.263) | Kích thước (m) 0.656 × 0.804 × 1.786 | Đã sửa thành 0.820 × 0.630 × 1.750 |
| 1 | Đối chiếu bằng script → Đức | 4 | Pedestrian (21.882, 8.596) | Kích thước (m) 0.655 × 0.724 × 1.945 | Đã sửa thành 0.540 × 0.560 × 1.800 |
| 1 | Đối chiếu bằng script → Đức | 4 | Cyclist (25.466, 4.139) | Kích thước (m) 2.221 × 1.000 × 1.695 | Đã sửa thành 1.880 × 0.670 × 1.700 |
| 1 | Đối chiếu bằng script → Đức | 4 | Pedestrian (21.86, 7.968) | Kích thước (m) 0.759 × 0.828 × 1.831 | Đã sửa thành 0.550 × 0.540 × 1.680 |
| 1 | Đối chiếu bằng script → Đức | 4 | Pedestrian (34.652, -3.818) | Kích thước (m) 1.031 × 0.897 × 1.775 | Đã sửa thành 0.780 × 0.650 × 1.680 |
| 1 | Đối chiếu bằng script → Đức | 4 | Pedestrian (34.749, -4.806) | Kích thước (m) 0.655 × 0.862 × 1.755 | Đã sửa thành 0.550 × 0.520 × 1.560 |
| 1 | Đối chiếu bằng script → Đức | 4 | Car (31.763, 6.12) | Kích thước (m) 3.240 × 1.350 × 1.060 | Đã sửa thành 4.000 × 1.750 × 1.510 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Pedestrian (23.149, 7.948) | Kích thước (m) 0.422 × 0.527 × 1.575 | Đã sửa thành 0.759 × 0.828 × 1.831 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Pedestrian (15.084, -5.168) | Kích thước (m) 0.635 × 0.568 × 1.811 | Đã sửa thành 0.969 × 0.724 × 1.952 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Pedestrian (33.108, -5.397) | Kích thước (m) 0.834 × 0.614 × 1.632 | Đã sửa thành 0.721 × 0.586 × 1.837 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Pedestrian (33.061, -3.766) | Kích thước (m) 0.720 × 0.709 × 1.763 | Đã sửa thành 1.031 × 0.897 × 1.775 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Pedestrian (14.702, -6.032) | Kích thước (m) 0.635 × 0.571 × 1.604 | Đã sửa thành 0.993 × 0.752 × 1.924 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Pedestrian (23.062, 8.554) | Kích thước (m) 0.598 × 0.554 × 1.657 | Đã sửa thành 0.655 × 0.724 × 1.945 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Van (33.015, 3.512) | Lớp | Đã sửa thành Car |
| 1 | Đối chiếu bằng script → Thủy | 9 | Pedestrian (33.357, -4.624) | Kích thước (m) 0.720 × 0.581 × 1.724 | Đã sửa thành 0.655 × 0.862 × 1.755 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Cyclist (20.388, 4.057) | Kích thước (m) 2.299 × 0.646 × 1.717 | Đã sửa thành 2.221 × 1.000 × 1.695 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Van (32.9, 0.352) | Bổ sung từ bản 2 | Đã sửa thành 5.990 × 2.610 × 2.510 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Car (31.445, 6.027) | Bổ sung từ bản 2 | Đã sửa thành 3.240 × 1.350 × 1.060 |
| 1 | Đối chiếu bằng script → Thủy | 9 | Cyclist (20.388, 4.057) | Hướng Cyclist (rad) 0.0 | Đã sửa thành -3.1276231699604042 |
| 1 | Đối chiếu bằng script → Thủy | 10 | Van (31.852, 3.483) | Thống nhất lớp cùng xe giữa hai frame nối | Đã sửa thành Car |
| 1 | Đối chiếu bằng script → Thủy | 11 | Van (31.22, 3.488) | Thống nhất lớp cùng xe giữa hai frame nối | Đã sửa thành Car |
| 1 | Đối chiếu bằng script → Thủy | 12 | Van (30.333, 3.477) | Thống nhất lớp cùng xe giữa hai frame nối | Đã sửa thành Car |
| 1 | Đối chiếu bằng script → Thủy | 13 | Van (29.391, 3.486) | Thống nhất lớp cùng xe giữa hai frame nối | Đã sửa thành Car |
| 1 | Đối chiếu bằng script → Thủy | 14 | Van (28.419, 3.486) | Thống nhất lớp cùng xe giữa hai frame nối | Đã sửa thành Car |
| 1 | Đối chiếu bằng script → Quang | 15 | Pedestrian (31.096, -4.22) | Kích thước (m) 0.473 × 0.446 × 1.421 | Đã sửa thành 0.757 × 0.628 × 1.756 |
| 1 | Đối chiếu bằng script → Quang | 15 | Pedestrian (30.781, -3.471) | Kích thước (m) 0.381 × 0.727 × 1.525 | Đã sửa thành 0.694 × 0.538 × 1.784 |
| 1 | Đối chiếu bằng script → Quang | 15 | Pedestrian (24.474, 8.312) | Kích thước (m) 0.384 × 0.467 × 1.462 | Đã sửa thành 0.367 × 0.541 × 1.505 |
| 1 | Đối chiếu bằng script → Thủy | 15 | Van (27.229, 3.705) | Lớp | Đã sửa thành Car |
| 1 | Đối chiếu bằng script → Quang | 15 | Pedestrian (24.488, 8.809) | Kích thước (m) 0.384 × 0.441 × 1.590 | Đã sửa thành 0.780 × 0.493 × 1.797 |
| 1 | Đối chiếu bằng script → Quang | 15 | Pedestrian (23.439, -8.767) | Kích thước (m) 0.760 × 0.546 × 1.871 | Đã sửa thành 0.941 × 0.509 × 1.873 |
| 1 | Đối chiếu bằng script → Quang | 15 | Car (23.745, 6.331) | Kích thước (m) 4.359 × 1.747 × 1.589 | Đã sửa thành 3.493 × 1.738 × 1.636 |
| 1 | Đối chiếu bằng script → Thủy | 15 | Car (31.488, 6.742) | Bổ sung từ bản 4 | Đã sửa thành 3.738 × 1.315 × 1.499 |
| 1 | Đối chiếu bằng script → Thủy | 15 | Van (37.507, 0.37) | Bổ sung từ bản 4 | Đã sửa thành 3.881 × 2.348 × 2.413 |

## Phase 2 · Đối chiếu GID 8 ở frame 4 và 9

| Frame | Bản đối chiếu | Bất đồng ban đầu | Kết quả sau khi chốt |
|---:|---|---|---|
| 4 | Nam và Đức | Bản gốc của Nam đặt Outside từ frame 4. Đức giữ người đi bộ tại (20,385 m, −8,848 m) và bật Occluded. | Lấy bản Nam vừa sửa làm chuẩn. Đồng bộ GID 8 tại (20,46 m, −9,22 m) và bật Occluded trong cả hai bản làm việc. Giữ nguyên 16 khối khác của Nam. Frame 4 có 17 khối. |
| 9 | Đức và Thủy | Đức giữ người đi bộ tại (22,119 m, −9,092 m) và bật Occluded. Track 8 của Thủy bắt đầu ở frame 10. | Thêm mốc frame 9 theo Đức vào đầu Track 8 của Thủy và bật Occluded. Frame 9 có 14 khối. |

Ghép thử ba bản làm việc của Nam, Đức và Thủy bằng `tools/ghep.py` trong phạm vi frame 0–15 cho kết quả từ 2 xuống 0 bất đồng ở hai frame gối. GID 8 nằm trên một Track xuyên suốt đoạn này. Xem [quyết định 11 và 12](QUYET_DINH.md).

## Phase 2 · Đối chiếu Thủy và Quang ở frame 15

| Đối tượng | Trước đối chiếu | Kết quả theo [quyết định 13–14](QUYET_DINH.md) |
|---|---|---|
| Car, GID 15 | Chỉ bản Thủy có xe tại (31,49 m, 6,74 m). | Bổ sung khối của Thủy vào Track 15 của Quang, đặt Outside ở frame 16. |
| Van, GID 16 | Chiều dài theo Thủy là 3,88 m, theo Quang là 5,30 m. | Đồng bộ tâm, hướng và kích thước theo Thủy ở frame 15. |

Hai bản làm việc đều có 10 khối tại frame 15. Ghép cả bốn đoạn bằng `tools/ghep.py` cho 4 bất đồng trên bản gốc và 0 trên bản đã sửa. [Bản ghép P2](nop_bai/p2/nhom.json) có 19 Track và 287 lượt cuboid trên 25 frame.

## Phase 2 · Rà bản ghép từ frame 0 đến 24

Bản ghép đã được mở trong CVAT ở chế độ **Color by → Instance** và xem lần lượt 25 frame. Bảng dưới phân biệt kết quả đối chiếu mã với các điểm còn rủi ro về chất lượng Track.

| Frame | Đối tượng | Quan sát | Kết quả |
|---|---|---|---|
| 4, 9, 15 | Các vật tại điểm nối | Sau khi ghép, số khối hiện lần lượt là 17, 14 và 10. | Không còn bất đồng theo công cụ ghép. [Bảng bàn giao frame 15](ban_giao/p2/Thuy_Quang_F15.csv) khớp 10 mã và lớp của bản nhóm. |
| 19–24 và 21–24 | Hai Car ở bên trái | Bản gốc Quang dùng mã 33 và 34 sau dãy 1–17. | Đổi thành 18 và 19 theo thứ tự xuất hiện. Đã đối chiếu 19 dòng của [sổ ID](SO_ID.csv) với từng Track. |
| 13–15 | Car 15 | Tâm XY từ (15,75 m, 6,00 m) sang (31,49 m, 6,74 m), cách nhau khoảng 15,76 m. Xe đổi hướng gần 180° sau một frame Outside. Vị trí mới gần vị trí của xe 13 ở frame 9 và xe 19 ở frame 21. | Giữ GID 15 ở frame 15 theo quyết định 15. Vẫn có nguy cơ nhầm hai xe đỗ. |
| 10–14 và 18–24 | Van 16 | Xe thùng trắng còn thấy trên ảnh khi Track đặt Outside ở frame 10–14. Từ frame 18, tâm khối cách gốc tọa độ LiDAR hơn 40 m. | Giữ nhãn đã bàn giao. Khoảng trống và giới hạn vùng gán cần được lưu ý khi đánh giá. |
| 15–16 và 21–24 | Kích thước xe | Chiều dài Van 16 thay đổi từ 3,88 m lên 5,30 m. Chiều dài Car 19 chênh khoảng 1,41 m trong đoạn cuối. | Giữ hình học theo bản đã chốt. Kích thước các Track này chưa ổn định theo mục 4 của guideline. |

**Đối soát dữ liệu.** Tính mỗi mã một lần ở mỗi frame có khối hiện, bỏ qua các mốc Outside. Kết quả gồm 172 lượt Pedestrian, 81 lượt Car, 20 lượt Van và 14 lượt Cyclist. Cả 287 lượt đều có mã, không trùng mã trong cùng frame và không có Track đổi lớp.
