# Báo cáo cá nhân — Trần Hữu Thủy – 2A202604042

## 1. Thông tin thành viên

- Họ tên: Trần Hữu Thủy
- MSSV: 2A202604042
- Email: <tranhuuthuy2003@gmail.com>
- STT trong nhóm: 3
- Khúc phụ trách: frame 9–15
- Vai trò: Quản lý sổ ID và đối chiếu mã khi bàn giao

## 2. Phần việc phụ trách

Tôi phụ trách gán cuboid và theo dõi vật thể trong 7 frame từ 9 đến 15. Tôi nhận danh sách `gid` từ Đức ở frame 9, đối chiếu từng vật trong đoạn của mình và bàn giao cho Quang ở frame 15. Theo phân công, tôi phụ trách kiểm chéo đoạn 15–24 của Quang và theo dõi lớp, vị trí, frame đầu, frame cuối và người cấp từng mã trong `SO_ID.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12).** Tôi gán độc lập 9 cuboid ở frame 0 và 6 cuboid ở frame 12. Tôi lưu kết quả dưới dạng JSON và CSV để nhóm so sánh số vật, lớp, kích thước và hướng.
- **Phase 1 (cuboid).** Bản gốc của tôi có 69 cuboid trong đoạn 9–15. Khi đối chiếu với Đức và Quang, nhóm bổ sung một xe Car và một xe Van ở mỗi frame gối 9 và 15. Bản chốt có 73 cuboid.
- **Kiểm chéo và sửa lỗi.** Tôi gán xe đi ngược chiều là Van, trong khi Đức ở frame 9 và Quang ở frame 15 đều chọn Car. Nhóm thống nhất dùng lớp Car cho xe này trong cả đoạn 9–15. Tại frame 15, nhóm dùng kích thước theo bản của tôi cho 6 khối có độ lệch trên 15%.
- **Phase 2 (tracking và `gid`).** Sau khi gộp các khối bằng Merge, tôi có 11 Track và 5 Shape đơn, tổng cộng 73 lượt cuboid. Tôi sửa lỗi hai xe cùng mang `gid 13` ở frame 9. Với người đi bộ mang `gid 8`, Track của tôi bắt đầu từ frame 10, còn Đức đã đánh dấu Occluded ở frame 9. Nhóm nối thêm mốc này vào Track 8, nâng số lượt cuboid trong đoạn lên 74.
- **Sổ ID và bàn giao.** Tôi gửi bảng gồm 10 mã tại frame 15 cho Quang qua GitHub, kèm lớp và tọa độ tâm của 6 người đi bộ, 3 xe Car và 1 xe Van. Sau kiểm chéo, bản của Quang có thêm Car `gid 15` và chiều dài Van `gid 16` được thống nhất ở mức 3,88 m tại frame 15. Sổ ID cuối cùng của nhóm có 19 mã.

## 4. Bằng chứng

- [Bảng hiệu chỉnh frame 0 và 12](https://github.com/LuuNhatNamm/K5-L2L3-Lab-Day26-nhom04n-Sequence-Tracking-ID/blob/136d9790fd3db204ed8e5a3ddc2aa4fa9889bc81/hieu_chinh/2A202604042_TranHuuThuy/F00_F12.csv)
- Phase 1 · [Bản gốc cá nhân](../../nop_bai/p1/goc/3.json) · [Bản làm việc của nhóm](https://github.com/LuuNhatNamm/K5-L2L3-Lab-Day26-nhom04n-Sequence-Tracking-ID/blob/main/nop_bai/p1/3.json)
- Phase 2 · [Bản gốc cá nhân](../../nop_bai/p2/goc/3.json) · [Bản làm việc của nhóm](https://github.com/LuuNhatNamm/K5-L2L3-Lab-Day26-nhom04n-Sequence-Tracking-ID/blob/main/nop_bai/p2/3.json)
- [Bảng bàn giao cho Quang tại frame 15](../../ban_giao/p2/Thuy_Quang_F15.csv) · [Sổ ID](https://github.com/LuuNhatNamm/K5-L2L3-Lab-Day26-nhom04n-Sequence-Tracking-ID/blob/main/SO_ID.csv)
- [Sổ quyết định](https://github.com/LuuNhatNamm/K5-L2L3-Lab-Day26-nhom04n-Sequence-Tracking-ID/blob/main/QUYET_DINH.md) · [Biên bản kiểm chéo](https://github.com/LuuNhatNamm/K5-L2L3-Lab-Day26-nhom04n-Sequence-Tracking-ID/blob/main/KIEM_CHEO.md)

## 5. Tự đánh giá và bài học rút ra

Ban đầu tôi nghĩ khi CVAT hiển thị `CUBOID TRACK` là đã nối thành công. Khi kiểm tra lại, tôi phát hiện cả 73 Track đều chỉ kéo dài một frame. Tôi phải gộp lại các khối của cùng một vật qua nhiều frame rồi điền lại `gid` cho 11 Track.

Lần sau tôi sẽ thử với một vật trước, tua qua các frame để kiểm tra Track và mở `DETAILS` để xác nhận `gid` sau khi gộp. Khi bàn giao, tôi sẽ so cả vị trí và hướng của xe ở các frame liền kề, nhất là khi xe biến mất rồi xuất hiện lại như trường hợp `gid 15`.
