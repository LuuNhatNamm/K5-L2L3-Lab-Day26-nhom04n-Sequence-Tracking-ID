# Báo cáo cá nhân — Lê Hoàng Đức – 2A202603334

## 1. Thông tin thành viên

- Họ tên: Lê Hoàng Đức
- MSSV: 2A202603334
- Email: 26ai.duclh2@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 4–9
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

Phụ trách gán cuboid và tracking cho khúc frame 4–9 (6 frame). Là người giữ guideline, tôi ghi lại các bất đồng ở bước hiệu chỉnh và các ca chưa có quy định vào `QUYET_DINH.md`, đồng thời gửi các ca khó cho Quang để tổng hợp. Ở Phase 1 tôi so frame gối 4 với Nam, frame 9 với Thủy và kiểm chéo đoạn 9–15 của Thủy. Ở Phase 2 tôi nhận ID từ Nam tại frame 4, đối chiếu từng vật và giữ các mã đã cấp, sau đó bàn giao danh sách vật ở frame 9 cùng số ID cuối cho Thủy.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12, so với 3 bạn còn lại. Có 2 điểm bất đồng, chủ yếu về việc có hay không có vật. Đã ghi vào `QUYET_DINH.md` các quy ước.
- **Phase 1 (cuboid):** Đoạn 4–9 có 87 lượt cuboid trong bản P1. Đã nộp file P1. Ở frame gối 4 so với Nam: đã khớp; ở frame 9 so với Thủy: Thủy đã kiểm tra. Ca khó: Van không nhìn được rõ, phải nội suy như đã ghi trong `QUYET_DINH.md`.
- **Kiểm chéo & sửa lỗi:** Kiểm đoạn 9–15 của Thủy, tìm được 0 lỗi đã báo Quang ghi vào `KIEM_CHEO.md`. Nhận 0 lỗi từ Nam về đoạn 4–9.
- **Phase 2 (tracking & `gid`):** Nhận bảng vật ở frame 4 từ Nam (gid 1–17, số cuối 17), đối chiếu từng vật và giữ 17 mã đã nhận. Trong đoạn phụ trách có 93 lượt cuboid thuộc 17 Track. GID 8 bật Occluded ở frame 4 và 9. Bàn giao 14 mã đang hiện ở frame 9 cho Thủy.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: [Sổ quyết định](../../QUYET_DINH.md), [sổ ID](../../SO_ID.csv) và [biên bản kiểm chéo](../../KIEM_CHEO.md).

## 5. Tự đánh giá và bài học rút ra

- Tôi hoàn thành đúng hạn phần cuboid khúc frame 4–9 ở Phase 1, đối chiếu frame gối 4 với Nam và frame 9 với Thủy, đồng thời kiểm chéo đoạn 9–15 của Thủy
- Ở Phase 2, tôi nối Track và gán `gid` theo bảng bàn giao của Nam, giữ nhất quán lớp và kích thước trong từng Track, rồi bàn giao danh sách vật ở frame 9 cho Thủy.
- Bài học rút ra: phải đối chiếu kỹ từng vật ở frame gối trước khi cấp ID mới, và ghi các ca chưa có quy định vào `QUYET_DINH.md` ngay để cả nhóm thống nhất, thay vì mỗi người tự xử lý một kiểu.
