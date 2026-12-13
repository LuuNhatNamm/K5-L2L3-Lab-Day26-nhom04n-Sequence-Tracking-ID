# Báo cáo nhóm — Day 26 · Sequence Tracking ID

**Nhóm 04n · K5 L2 · Cập nhật ngày 13/12/2026**

Nhóm đã ghép đủ 25 frame ở cả hai giai đoạn. Phase 1 có 288 cuboid. [Phase 2](../../nop_bai/p2/nhom.json) có 19 Track và 287 lượt cuboid. Công cụ ghép không còn báo bất đồng tại các frame 4, 9 và 15.

## 1. Thông tin nhóm

Nhóm 04n gồm 4 thành viên. Số thứ tự trong [bảng phân công](../../TEAM.md) cũng là số dùng để đặt tên tệp JSON cá nhân.

| STT | Thành viên | MSSV | Frame | Vai trò |
|---:|---|---|---|---|
| 1 | Lưu Nhật Nam | 2A202603243 | 0–4 | Trưởng nhóm, quản lý Git và ghép dữ liệu |
| 2 | Lê Hoàng Đức | 2A202603334 | 4–9 | Phụ trách hướng dẫn gán nhãn và sổ quyết định |
| 3 | Trần Hữu Thủy | 2A202604042 | 9–15 | Quản lý sổ ID và đối chiếu mã khi bàn giao |
| 4 | Nguyễn Mạnh Quang | 2A202603241 | 15–24 | Phụ trách kiểm soát chất lượng và tổng hợp báo cáo |

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm dùng frame 0 và 12 để hiệu chỉnh trước khi chia đoạn. Mỗi người gán độc lập rồi đối chiếu số vật, lớp, hướng và kích thước. [Bản hiệu chỉnh của Nam](../../hieu_chinh/2A202603243_LuuNhatNam/F00_F12.csv) có 16 khối ở frame 0 và 13 khối ở frame 12. Nhóm ghi nhận **2 điểm bất đồng ban đầu** và thống nhất cách xử lý trong [sổ quyết định, mục 1–2](../../QUYET_DINH.md).

| Tình huống | Quy ước khi hiệu chỉnh | Dài × rộng × cao |
|---|---|---|
| Xe Van chỉ thấy rõ phần đuôi | Giữ lớp Van và ước lượng kích thước toàn xe | 5,99 × 2,61 × 2,51 m |
| Xe Car thứ ba đỗ bên trái có ít điểm để đo | Giữ lớp Car và dùng kích thước ước lượng đã thống nhất | 3,24 × 1,35 × 1,06 m |

Nhóm chia đoạn theo số lượng vật thể. Hai người liền kề cùng làm một frame để so sánh trước khi ghép. Ở Phase 1, mỗi người vẽ cuboid dạng Shape và để trống `gid`. Ở Phase 2, nhóm dùng bản P1 đã chốt làm dữ liệu đầu vào, nối các khối của cùng một vật thành Track và duy trì `gid` qua các đoạn.

Nhóm lưu riêng bản xuất ban đầu trong `goc/` và chỉ sửa bản làm việc. Phân công kiểm chéo theo vòng gồm Nam kiểm đoạn của Đức, Đức kiểm đoạn của Thủy, Thủy kiểm đoạn của Quang và Quang kiểm đoạn của Nam. [Biên bản kiểm chéo](../../KIEM_CHEO.md) ghi các khác biệt đã đối chiếu và cách xử lý.

## 3. Số liệu bất đồng trước và sau xử lý

Nhóm chạy lại [công cụ ghép](../../tools/ghep.py) với bản gốc và bản làm việc trên cùng phạm vi. Mỗi dòng tương ứng với một vấn đề mà công cụ phát hiện tại frame gối. Hai bất đồng trong buổi hiệu chỉnh được tính riêng.

| Giai đoạn và phạm vi | Trước xử lý | Sau xử lý | Loại thường gặp nhất |
|---|---:|---:|---|
| Phase 1 · 4 người, frame 0–24 | 31 | 0 | 24 dòng lệch kích thước quá 15% |
| Phase 2 · 4 người, frame 0–24 | 4 | 0 | 3 trường hợp chỉ một bên gán và 1 trường hợp lệch kích thước quá 15% |

### Phase 1

| Frame gối | Cặp đối chiếu | Kích thước | Chỉ một bên gán | Khác lớp | Khác hướng | Tổng |
|---:|---|---:|---:|---:|---:|---:|
| 4 | Nam và Đức | 10 | 0 | 0 | 0 | 10 |
| 9 | Đức và Thủy | 8 | 2 | 1 | 1 | 12 |
| 15 | Thủy và Quang | 6 | 2 | 1 | 0 | 9 |
| **Tổng** | | **24** | **4** | **2** | **1** | **31** |

Nhóm lấy kích thước theo bản của Nam ở frame 4, Đức ở frame 9 và Thủy ở frame 15. Năm lần sửa lớp xe ở frame 10–14 là các điều chỉnh tiếp theo để giữ cùng lớp cho một vật, nên không cộng vào 31 dòng bất đồng ở frame gối. [Bản ghép Phase 1](../../nop_bai/p1/nhom.json) được lưu tại commit `00590bf`.

### Phase 2

Mỗi vật chỉ được tính một lần tại frame gối. Nhóm giữ GID 8 và bật Occluded ở frame 4 và 9. Tại frame 15, nhóm chọn bản của Thủy cho cả hai xe, bổ sung Car GID 15 và điều chỉnh chiều dài Van GID 16 từ 5,30 m về 3,88 m trong bản của Quang. Sau khi sửa, hai bản đều có 10 khối ở frame 15.

[Sổ ID](../../SO_ID.csv) ghi 19 mã liên tiếp. Nam cấp mã 1–17 ở frame 0. Đoạn của Quang có hai xe mới ở frame 19 và 21. Nhóm đổi mã 33 và 34 trong bản làm việc thành 18 và 19. Tổng cộng có 172 lượt người đi bộ, 81 lượt Car, 20 lượt Van và 14 lượt Cyclist. Không có hai khối đang hiện cùng mã trong một frame.

**Giới hạn của kết quả.** Khi xem lại 25 frame theo màu Instance trong CVAT, có hai điểm cần lưu ý ngoài các bất đồng ở frame gối. Car 15 được giữ theo [bàn giao của Thủy](../../ban_giao/p2/Thuy_Quang_F15.csv) dù tâm xe thay đổi khoảng 15,76 m từ frame 13 đến 15 và hướng gần như đảo ngược. Van 16 vẫn thấy trên ảnh ở frame 10–14 trong khi Track đặt Outside. Từ frame 18, tâm Van cách gốc LiDAR hơn 40 m. [Biên bản kiểm chéo](../../KIEM_CHEO.md) ghi các mốc này và các trường hợp kích thước chưa ổn định.

## 4. Ba ca khó nhất

### 1. Xe đi ngược chiều đổi lớp giữa các đoạn, frame 9–15

Ở frame 9, Đức chọn Car còn Thủy chọn Van. Ở frame 15, Thủy chọn Van còn Quang chọn Car. Nhóm xác định đây là cùng một xe đi ngược chiều, thống nhất Car theo Đức ở frame 9 và Quang ở frame 15, rồi đổi lớp ở cả năm frame giữa. Cách xử lý này giữ một lớp xuyên suốt quỹ đạo của xe.

### 2. Hướng của người đi xe đạp, frame 9

Hai bản của Đức và Thủy lệch hướng quá 15°. Nhóm đối chiếu frame 8–10 và thấy tọa độ X của xe giảm dần khi xe tiến về phía camera. Nhóm chọn hướng theo bản của Đức để mũi khối khớp với chiều di chuyển.

### 3. Người đi bộ bị che tạm thời, GID 8 tại frame 4 và 9

Ở frame 4, Nam đặt Outside trong bản gốc, còn Đức giữ khối và bật Occluded. Ở frame 9, Đức vẫn giữ khối nhưng Track của Thủy chỉ bắt đầu từ frame 10. Hai khối sau khi chốt đều có 3 điểm LiDAR bên trong.

Dựa trên quỹ đạo ở các frame liền kề, nhóm thống nhất giữ cùng `gid 8` và bật Occluded ở hai frame. Frame 4 lấy theo bản Nam đã sửa, giữ nguyên 16 khối khác. Frame 9 lấy theo bản Đức và nối vào đầu Track 8 của Thủy. Quyết định này áp dụng cho việc duy trì Track trong Phase 2. Nhóm giữ nguyên ngưỡng gán mới ở Phase 1 và dữ liệu đã khóa.

## 5. Tổng hợp đóng góp

Số lượt cuboid dưới đây được tính trong đoạn phụ trách của từng người, bao gồm frame gối. Vì vậy không cộng trực tiếp các hàng để tính tổng số khối của nhóm.

| Thành viên | P1 sau đối chiếu | P2 sau đối chiếu | Đóng góp và bằng chứng |
|---|---:|---:|---|
| Lưu Nhật Nam | 84 | 85 | Ghép P1, cấp mã 1–17, sửa hướng xe `gid 15` ở frame 0 và ghép và đối chiếu 25 frame. [Báo cáo cá nhân](2A202603243_LuuNhatNam.md) |
| Lê Hoàng Đức | 87 | 93 | Ghi quy ước hiệu chỉnh, xử lý hướng Cyclist và nối 17 Track qua đoạn 4–9. [Báo cáo cá nhân](2A202603334_LeHoangDuc.md) |
| Trần Hữu Thủy | 73 | 74 | Thống nhất lớp xe đi ngược chiều, chuẩn bị danh sách bàn giao frame 15 cho Quang. [Bản P2](../../nop_bai/p2/3.json) |
| Nguyễn Mạnh Quang | 83 | 76 | Gán đoạn 15–24, bàn giao dữ liệu theo dõi và bản gốc để kiểm chéo với Thủy. [Báo cáo cá nhân](2A202603241_NguyenManhQuang.md) |

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- **Kiểm tra hướng trên ba frame liên tiếp.** Khi khó phân biệt đầu và đuôi xe, xem thêm frame trước và sau. Với xe đứng yên, đối chiếu đầu đèn và phần đuôi trên ảnh camera để phát hiện khối bị đảo hướng.
- **Bàn giao cả kích thước và vị trí.** Tại mỗi frame gối, ghi cùng `gid` các thông tin về lớp, tâm, chiều dài, rộng, cao và hướng. Ưu tiên so ba kích thước vì nhóm đã gặp 24 trong 31 bất đồng P1 ở tiêu chí này.
- **Quy định rõ cách xử lý khi chỉ có 1–9 điểm LiDAR.** Tách trường hợp phát hiện vật mới khỏi trường hợp một Track đã xác định bị che tạm thời. Với Track đang theo dõi, đối chiếu ảnh và quỹ đạo hai phía trước khi chọn Occluded hay Outside. Ghi quyết định ngay vào sổ để người nhận đoạn sau áp dụng nhất quán.
