# Báo cáo cá nhân — LeHoangDuc-2A202603334

## 1. Thông tin thành viên

- Họ tên: Lê Hoàng Đức
- MSSV: 2A202603334
- Email: 26ai.duclh2@vinuni.edu.vn
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): F04-F09
- Vai trò trong nhóm: Giữ guideline

## 2. Phần việc phụ trách

Phụ trách gán cuboid và tracking cho khúc frame 4–9 (6 frame). Là người giữ guideline, tôi ghi lại các bất đồng ở bước hiệu chỉnh và các ca chưa có quy định vào `QUYET_DINH.md`, đồng thời gửi các ca khó cho Quang để tổng hợp. Ở Phase 1 tôi so frame gối 4 với Nam, frame 9 với Thủy và kiểm chéo đoạn 9–15 của Thủy. Ở Phase 2 tôi nhận ID từ Nam tại frame 4, đối chiếu từng vật rồi cấp ID tiếp, sau đó bàn giao danh sách vật ở frame 9 cùng số ID cuối cho Thủy.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12, so với 3 bạn còn lại. Có 2 điểm bất đồng, chủ yếu về việc có hay không có vật. Đã ghi vào `QUYET_DINH.md` các quy ước
- **Phase 1 (cuboid):** Gán đủ frame 4–9, 17 vật. Đã nộp file P1. Ở frame gối 4 so với Nam: đã khớp; ở frame 9 so với Thủy: Thủy đã kiểm tra. Ca khó: Van không nhìn được rõ, phải nội suy như đã ghi trong quyet_dinh.md
- **Kiểm chéo & sửa lỗi:** Kiểm đoạn 9–15 của Thủy, tìm được 0 lỗi đã báo Quang ghi vào `KIEM_CHEO.md`. Nhận 0 lỗi từ Nam về đoạn 4–9 
- **Phase 2 (tracking & `gid`):** Nhận bảng vật ở frame 4 từ Nam (gid 1–17, số cuối 17), đối chiếu từng vật rồi cấp ID mới từ 18. Gộp 17 Track bằng Merge, giữ 0 Shape đơn, điền `gid` theo sổ. Xử lý 0 ca vật biến mất/xuất hiện lại. Bàn giao cho Thủy danh sách vật ở frame 9.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`,  (các dòng do STT 2 cấp), `KIEM_CHEO.md` (dòng kiểm Thủy)

## 5. Tự đánh giá và bài học rút ra

- Tôi hoàn thành đúng hạn phần cuboid khúc frame 4–9 ở Phase 1, đối chiếu frame gối 4 với Nam và frame 9 với Thủy, đồng thời kiểm chéo đoạn 9–15 của Thủy
- Ở Phase 2, tôi nối Track và gán `gid` theo bảng bàn giao của Nam, giữ nhất quán lớp và kích thước trong từng Track, rồi bàn giao danh sách vật ở frame 9 cho Thủy.
- Bài học rút ra: phải đối chiếu kỹ từng vật ở frame gối trước khi cấp ID mới, và ghi các ca chưa có quy định vào `QUYET_DINH.md` ngay để cả nhóm thống nhất, thay vì mỗi người tự xử lý một kiểu.