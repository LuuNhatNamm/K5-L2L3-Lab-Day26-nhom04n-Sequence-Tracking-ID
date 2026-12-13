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
- **Phase 1 (cuboid):** Đoạn 15–24 có 83 lượt cuboid. Ở frame 15 nhóm chọn kích thước của Thủy cho sáu khối và chọn lớp Car theo bản của tôi cho xe đi ngược chiều. Bản ghép P1 sau xử lý không còn bất đồng tại các frame gối.
- **Kiểm chéo và sửa lỗi:** [Biên bản kiểm chéo](../../KIEM_CHEO.md) ghi các chênh lệch tại frame bàn giao. Ở P2, bản làm việc bổ sung Car GID 15 và đồng bộ Van GID 16 theo bản của Thủy. Bản gốc có 75 lượt cuboid, bản sau kiểm chéo có 76.
- **Phase 2 (tracking và `gid`):** Bản đầu có 71 dòng cảnh báo, trong đó có 68 dòng thiếu mã ở frame 16–24. Bản cập nhật đã có GID 12 cho xe tại (23,5 m, 6,3 m) và đủ mã ở đoạn sau. Hai xe dùng mã 33 và 34 trong bản gốc được đổi thành 18 và 19 trên bản làm việc. Khi ghép bốn bản gốc đã cập nhật còn 4 bất đồng. Sau kiểm chéo cả nhóm còn 0 bất đồng theo công cụ ghép.
- **Báo cáo nhóm:** Viết [group_report.md](./group_report.md), nêu rõ số liệu có thể xác minh, các quyết định nhóm và những phần còn thiếu bằng chứng.

## 4. Bằng chứng

- Bản làm việc P1: `nop_bai/p1/4.json`
- Bản gốc P1: [4.json](../../nop_bai/p1/goc/4.json)
- Bản gốc P2: `nop_bai/p2/goc/4.json`
- Bản làm việc P2: `nop_bai/p2/4.json`
- [Bảng bàn giao của Thủy tại frame 15](../../ban_giao/p2/Thuy_Quang_F15.csv)
- Biên bản QC: `KIEM_CHEO.md`
- Các quyết định nhóm: `QUYET_DINH.md`

## 5. Tự đánh giá và bài học rút ra

Tôi đã tổng hợp được lịch sử các bất đồng P1 và kiểm tra lại các file cá nhân P2 bằng công cụ ghép, giúp phát hiện rõ lỗi thiếu `gid` và chênh lệch ở frame bàn giao. Ở lần kiểm tra đầu, điểm còn thiếu là chưa có bảng hiệu chỉnh F0/F12 đầy đủ, sổ ID chung chưa được cập nhật, bản gốc P1 của tôi chưa có trong checkout hiện tại, và P2 chưa được kiểm tra trực quan hoàn chỉnh.

Kế hoạch sau lần kiểm tra đầu là đồng bộ bản làm việc P1 đã sửa, xác nhận và bổ sung bản gốc P1, cập nhật `SO_ID.csv`, sửa `gid` theo bàn giao và rà từng cảnh báo P2. Bản ghép sau đó đã được rà từ frame 0 đến 24 với Color by → Instance. Các điểm cần lưu ý về GID 15 và 16 được ghi trong biên bản.

Lần sau, tôi sẽ ghi nhận ngay từng vấn đề và trạng thái sửa vào biên bản, đồng thời lưu bằng chứng của bước kiểm tra trực quan.
