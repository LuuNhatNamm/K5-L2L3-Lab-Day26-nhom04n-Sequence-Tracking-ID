# Báo cáo cá nhân — Nguyễn Mạnh Quang

## 1. Thông tin thành viên

- Họ tên: Nguyễn Mạnh Quang
- MSSV: 2A202603241
- Email: quangkebg123@gmail.com
- STT trong nhóm: 4
- Khúc phụ trách: frame 15–24
- Vai trò: QC, kiểm hướng/kích thước ở frame gối và tổng hợp báo cáo nhóm

## 2. Phần việc phụ trách

Tôi phụ trách khúc frame 15–24 trong P1 và P2. Ở các frame gối, tôi đối chiếu frame 15 với Thủy; theo phân công, tôi cũng kiểm chéo khúc frame 0–4 của Nam. Vai trò QC gồm tổng hợp các góp ý kiểm tra vào `KIEM_CHEO.md`, theo dõi lỗi trong CSV ghép và xác nhận tình trạng sửa.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Có tham gia bước hiệu chỉnh chung theo quy trình nhóm. Tuy nhiên, trong các file hiện tìm thấy chưa có CSV hiệu chỉnh của tôi hoặc biên bản ghi riêng số bất đồng của Quang ở hai frame; tôi không tự ước lượng số liệu này trong báo cáo.
- **Phase 1 (cuboid):** Có file làm việc `nop_bai/p1/4.json` cho khúc được phân công. Biên bản P1 ghi các sai khác kích thước tại frame 15 và quyết định dùng kích thước theo bản Thủy cho sáu khối. Bản ghép P1 đã sửa trên nhánh nhóm cho kết quả 0 cảnh báo từ công cụ; tuy vậy, snapshot P1 trên các nhánh cá nhân chưa đồng bộ và lần kiểm tra đó còn cảnh báo, nên cần giữ đúng bản làm việc đã sửa khi đồng bộ.
- **Kiểm chéo và sửa lỗi:** Tổng hợp các kết quả có bằng chứng vào [KIEM_CHEO.md](../../KIEM_CHEO.md), gồm lịch sử P1, số liệu ghép lại và các cảnh báo P2 còn mở. P1 đã được kiểm tra tự động về lớp, kích thước và hướng tại frame gối; kiểm tra trực quan toàn bộ bằng point cloud/ảnh camera chưa được xác nhận trong hồ sơ.
- **Phase 2 (tracking và `gid`):** Đối chiếu CSV bàn giao F15 của Thủy với file P2 của tôi. Các vật ở frame 15 được nhận diện theo vị trí/lớp; riêng Car tại khoảng (23,5 m, 6,3 m) có `gid=12` trong bàn giao nhưng `gid` còn trống trong track của tôi. Lần ghép kiểm tra hiện tại báo tổng cộng 71 dòng: 68 thiếu `gid` ở frame 16–24, một lệch `gid` tại frame 15 và hai chênh lệch vật ở frame gối 4/9. Tôi chưa hoàn tất việc điền `gid` và chưa xác nhận màu Instance/tính liên tục trên bản ghép cuối.
- **Báo cáo nhóm:** Viết [group_report.md](./group_report.md), nêu rõ số liệu có thể xác minh, các quyết định nhóm và những phần còn thiếu bằng chứng.

## 4. Bằng chứng

- Bản làm việc P1: `nop_bai/p1/4.json`
- Bản gốc P1: `nop_bai/p1/goc/4.json` chưa có trong working tree hiện tại; cần đồng bộ bản gốc đã lưu trên nhánh nhóm, không tạo bản gốc bằng cách chép từ file đã sửa.
- Bản gốc P2: `nop_bai/p2/goc/4.json`
- Bản làm việc P2: `nop_bai/p2/4.json`
- Bàn giao ID frame 15: `ban_giao/p2/Thuy_Quang_F15.csv`
- Biên bản QC: `KIEM_CHEO.md`
- Các quyết định nhóm: `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

Tôi đã tổng hợp được lịch sử các bất đồng P1 và kiểm tra lại các file cá nhân P2 bằng công cụ ghép, giúp phát hiện rõ lỗi thiếu `gid` và chênh lệch ở frame bàn giao. Điểm còn thiếu là chưa có bảng hiệu chỉnh F0/F12 đầy đủ, sổ ID chung chưa được cập nhật, bản gốc P1 của tôi chưa có trong checkout hiện tại, và P2 chưa được kiểm tra trực quan hoàn chỉnh.

Trước khi nộp, tôi cần đồng bộ bản làm việc P1 đã sửa, xác nhận và bổ sung bản gốc P1, cập nhật `SO_ID.csv`, sửa `gid` theo bàn giao và rà từng cảnh báo P2. Sau đó cần ghép lại, mở trong CVAT, bật Color by → Instance và cùng Nam kiểm tra đủ frame 0–24. Lần sau, tôi sẽ ghi nhận ngay từng vấn đề và trạng thái sửa vào biên bản, đồng thời lưu bằng chứng của bước kiểm tra trực quan.
