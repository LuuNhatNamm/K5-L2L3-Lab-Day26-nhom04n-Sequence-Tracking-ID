# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Van chỉ thấy phần đuôi | Có giữ khối khi khó xác định kích thước? | Giữ Van, ước lượng dài × rộng × cao là 5,99 × 2,61 × 2,51 m. | Đức |
| 2 | Car thứ ba đỗ bên trái | Có giữ xe khi ít điểm để đo kích thước? | Giữ Car, ước lượng dài × rộng × cao là 3,24 × 1,35 × 1,06 m. | Đức |
| 3 | 4, 10 khối lệch kích thước | Dùng kích thước của ai? | Lấy dài, rộng và cao theo bản 1 của Nam. | Nam |
| 4 | 9, 8 khối lệch kích thước | Dùng kích thước của ai? | Lấy dài, rộng và cao theo bản 2 của Đức. |  Đức|
| 5 | 9, xe tại (32,9 m, 3,5 m) | Car hay Van? | Chọn Car theo bản 2 của Đức. |  Thủy|
| 6 | 15, 6 khối lệch kích thước | Dùng kích thước của ai? | Lấy dài, rộng và cao theo bản 3 của Thủy. |  Quang|
| 7 | 15, xe tại (27,2 m, 3,7 m) | Van hay Car? | Chọn Car theo bản 4 của Quang. | Quang |
| 8 | 9–15, xe đi ngược chiều | Giữ lớp nào trong cả đoạn? | Thống nhất Car ở hai frame nối và chuyển cùng xe từ Van sang Car tại frame 10–14. | Nam |
| 9 | 9 và 15, Car đỗ và Van | Có giữ bốn khối chỉ một bên gán? | Giữ cả bốn. Bổ sung vào bản 3 theo Đức ở frame 9 và Quang ở frame 15. | Nam |
| 10 | 9, Cyclist | Hướng nào phù hợp với chuyển động? | Theo bản 2 của Đức. Xe đi về phía camera, tọa độ X giảm từ frame 8 đến 10. | Nam |
| 11 | P2, frame 4, Pedestrian `gid 8` | Bản gốc của Nam đặt Outside, Đức giữ khối bị che. | Lấy bản Nam vừa sửa làm chuẩn cho cả 17 khối. Giữ nguyên 16 khối khác và dùng tâm (20,46 m, −9,22 m) của Nam cho `gid 8`, bật Occluded và tắt Outside. | Nam |
| 12 | P2, frame 9, Pedestrian `gid 8` | Đức giữ khối bị che, bản Thủy bắt đầu từ frame 10. | Thủy và Đức thống nhất nối Track về frame 9 theo bản Đức, giữ `gid 8`, bật Occluded và tắt Outside ở frame này. | Nam |

Hai quyết định trên chỉ áp dụng cho Track 8 ở Phase 2. Khối chốt theo Nam ở frame 4 và khối chốt theo Đức ở frame 9 đều chứa 3 điểm LiDAR. Dựa trên quỹ đạo ở các frame liền kề, nhóm thống nhất coi đây là hai lần người đi bộ bị che tạm thời. Nhóm giữ cùng một ID và giữ nguyên dữ liệu Phase 1.

## Phase 2 · Bàn giao frame 15 và đánh số hai xe cuối chuỗi

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 13 | 15, Car `gid 15` | Chỉ Thủy có khối ở frame gối. Có giữ xe? | Giữ Car theo Thủy tại (31,49 m, 6,74 m). Nối vào Track 15 của Quang tại frame 15 và đặt Outside ở frame 16. | Nam |
| 14 | 15, Van `gid 16` | Chọn chiều dài 3,88 m hay 5,30 m? | Dùng khối của Thủy tại (37,51 m, 0,37 m), kích thước 3,881 × 2,348 × 2,413 m và hướng theo Thủy. Giữ các mốc từ frame 16 của Quang. | Nam |
| 15 | 15, Car `gid 15` | Có nối vào GID 13 khi tâm và hướng thay đổi so với frame 13? | Nam chốt giữ GID 15 theo [bảng bàn giao của Thủy](ban_giao/p2/Thuy_Quang_F15.csv). Giữ riêng GID 13 và xe xuất hiện ở frame 21. Ghi nhận nguy cơ nhầm xe trong biên bản kiểm chéo. | Nam |
| 16 | 19–24, hai Car trong đoạn của Quang | Làm thế nào để đánh số liên tiếp sau GID 17? | Đổi 33 thành 18 từ frame 19 và 34 thành 19 từ frame 21. Chỉ đổi mã trên bản làm việc, giữ nguyên hình học và tệp gốc. | Nam |
