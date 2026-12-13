# Báo cáo cá nhân — Lưu Nhật Nam – 2A202603243

## 1. Thông tin thành viên

| Thông tin | Nội dung |
|---|---|
| Họ tên | Lưu Nhật Nam |
| MSSV | 2A202603243 |
| Email | lnnam.dhkl16a2hn@sv.edu.uneti.vn |
| Nhóm | 04n · K5 L2 |
| STT và tệp cá nhân | 1 · `1.json` |
| Khúc phụ trách | Frame 0–4, gối với Lê Hoàng Đức tại frame 4 |
| Vai trò | Trưởng nhóm, quản lý kho Git và ghép dữ liệu |

## 2. Phần việc phụ trách

Em phụ trách gán cuboid và theo dõi các vật thể từ frame 0 đến frame 4. Trong vai trò trưởng nhóm, em phân công các đoạn, tổng hợp kết quả của bốn thành viên và cùng nhóm thống nhất cách xử lý những khối khác nhau tại các frame gối. Ở Phase 2, em cấp `gid` đầu tiên cho nhóm và phụ trách kiểm chéo đoạn 4–9 của Đức.

## 3. Đóng góp cụ thể

### Hiệu chỉnh ở frame 0 và 12

Bản hiệu chỉnh của em có 16 cuboid ở frame 0 và 13 cuboid ở frame 12. Em lưu kết quả ở cả dạng JSON và bảng CSV để nhóm đối chiếu lớp, vị trí, kích thước và hướng của từng khối.

### Phase 1 và xử lý bất đồng

Bản Phase 1 của em có 84 cuboid trong đoạn 0–4. Khi ghép dữ liệu của nhóm, công cụ phát hiện 31 bất đồng tại các frame 4, 9 và 15.

- Ở frame 4, nhóm dùng kích thước theo bản 1 của em cho 10 khối lệch nhau.
- Ở frame 9, nhóm lấy kích thước theo bản 2. Ở frame 15, nhóm lấy kích thước theo bản 3 và chốt lớp của xe đi ngược chiều theo bản 4.
- Với chiếc xe đi ngược chiều, nhóm thống nhất lớp `Car` từ frame 9 đến 15, bao gồm cả năm frame ở giữa.

Sau khi xử lý, bản ghép có 288 cuboid trên 25 frame. Công cụ ghép không còn báo bất đồng ở ba frame gối. Nhóm lưu mốc Phase 1 tại commit `00590bf`.

### Phase 2 và kiểm tra Track

Em gán `gid` cho các vật ở frame 0 và 1, dùng công cụ hỗ trợ nối các cuboid thành Track rồi rà lại trên CVAT. Bản chốt có 17 Track gồm 11 người đi bộ, 4 ô tô, 1 xe van và 1 người đi xe đạp. Ở frame 0, khối của xe đỗ bên trái ảnh (`gid` 15) bị đảo hướng gần 180° so với các frame sau. Bản chốt đã sửa hướng của khối này.

| Frame | Số cuboid mỗi frame | GID xuất hiện |
|---|---:|---|
| 0–3 | 17 | 1–17 |
| 4 | 17 | 1–17, trong đó GID 8 bật Occluded |

Bản gốc của em có 84 cuboid và đặt Track 8 ở trạng thái Outside từ frame 4. Sau khi đối chiếu với Đức, nhóm thống nhất giữ người đi bộ này ở frame 4 với `gid` 8 và bật Occluded. Bản làm việc có 85 lượt cuboid trong 5 frame, không có khối thiếu `gid` hoặc hai khối trùng `gid` trong cùng một frame.

## 4. Bằng chứng

- [Bảng hiệu chỉnh frame 0 và 12](../../hieu_chinh/2A202603243_LuuNhatNam/F00_F12.csv)
- Phase 1 · [Bản gốc cá nhân](../../nop_bai/p1/goc/1.json) · [Bản làm việc](../../nop_bai/p1/1.json) · [Bản ghép nhóm](../../nop_bai/p1/nhom.json)
- Phase 2 · [Bản gốc cá nhân](../../nop_bai/p2/goc/1.json) · [Bản làm việc](../../nop_bai/p2/1.json)
- [Sổ quyết định](../../QUYET_DINH.md) · [Biên bản kiểm chéo](../../KIEM_CHEO.md)

## 5. Tự đánh giá và bài học rút ra

Em cần kiểm tra kỹ từng cuboid để tránh nhầm hướng, nhất là khi nhìn xe từ phía sau. Ở frame gối, em cần so sánh cả chiều dài, chiều rộng và chiều cao với bản của bạn phụ trách đoạn kế tiếp để tránh trường hợp cùng một vật nhưng kích thước khối không khớp.
