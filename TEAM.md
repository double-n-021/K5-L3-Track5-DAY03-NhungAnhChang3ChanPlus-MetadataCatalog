# TEAM · Track 5 · Day 03

- **Tên nhóm:** NhungAnhChang3ChanPlus
- **Lớp:** L3 - Track 5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | Jay-Gabriel | | | Vị trí 1 · Kỹ thuật (Pipeline & Lineage tự động) | Cuối buổi: setup môi trường (`check_setup.py`), chạy `chay_pipeline.py`, `lineage.py --tac-dong thanh_toan` và `--ghi`; trả lời Câu 1, 2, 4 trong `ngay-03/lab-catalog.md`; điền `Kết quả của mảng kỹ thuật` & đối chiếu `lineage-tu-dong.md`; chạy `py -m labkit` và đẩy lên `main`. Trước Day 4: chạy lại `lineage.py --ghi`, cập nhật `charter-v0.md`, `muc-truong-thanh.md`, chạy `py -m labkit --ngay-4`. |
| 2 | thbao4545 | | | Vị trí 2 · Kỹ thuật (Điều tra SQL & Bằng chứng lỗi) | Cuối buổi: đọc `du-lieu/sql/01..05` và `phan-tich/dinh-nghia-{a,b,c}.sql`; đối chiếu `du-lieu/raw/thanh_toan.csv` và `chuyen_di.csv` để tìm bằng chứng phân biệt lỗi dữ liệu vs dao động thật (Câu 3 `ngay-03/lab-catalog.md`); khôi phục SQL gốc (`git checkout du-lieu/sql/`) nếu có sửa thử. Trước Day 4: rà 3 bảng `tai_xe_*` và mã trùng `-B` cho `golden-record-tai-xe.md`. |
| 3 | double-n-021 | Bùi Đặng Nhật Nguyên | 2A202603937 | Vị trí 3 · Nghiệp vụ (Glossary & Data Contract) | Cuối buổi: dùng `docs/lab/lab-ngay-3.html` viết 2 thuật ngữ trong `capstone/thuat-ngu.md` ("Chuyến hoàn thành", "Doanh thu theo kênh") đủ 3 thành phần + loại trừ + steward + người duyệt đúng tầng; viết `capstone/catalog/hop-dong-chuyen-di.md` (owner nghiệp vụ, 9 trường schema, ngưỡng chất lượng bằng số, số ngày báo trước, 4 bên dùng). Trước Day 4: mở rộng `thuat-ngu.md` lên >= 10 thuật ngữ. |
| 4 | Hung-341 | | | Vị trí 4 · Nghiệp vụ (Catalog 11 bảng & Lineage tay) | Cuối buổi: điền `capstone/catalog/README.md` (>= 8 dòng đường đi doanh thu; owner nghiệp vụ, tách steward/custodian, PII `Có`/`Không`, CDE); vẽ Mermaid lineage tay + bảng biến đổi + tác động trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md` (gồm bước ngoài SQL). Trước Day 4: hoàn thiện 3 bảng tài xế và `capstone/catalog/golden-record-tai-xe.md`. |
| 5 | AnK17-UIT | | | Vị trí 5 · Quan sát viên & Điều phối Demo | Cuối buổi: giữ nhịp 45 phút theo `CHECKPOINTS.md`, soát chéo 3 lỗi cấm của `RUBRIC.md`, chấm 5 tiêu chí (`0`/`10`/`20` + `Tổng`) vào `ngay-03/lab-catalog.md`; điều phối điền 3 file `ngay-03/ca-{1,2,3}-*.md`; chốt bài Demo 2 phút (12:45–13:00). Trước Day 4: rà soát tổng thể 9 file nhóm đạt chuẩn `RUBRIC.md`. |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | @double-n-021 | @AnK17-UIT | @Hung-341 | @Jay-Gabriel, @thbao4545 |
| Ca 2 · Citigroup | @Jay-Gabriel | @double-n-021 | @AnK17-UIT | @Hung-341, @thbao4545 |
| Ca 3 · Target Canada | @Hung-341 | @AnK17-UIT | @thbao4545 | @double-n-021, @Jay-Gabriel |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @double-n-021

- **Họ và tên · MSSV:** Bùi Đặng Nhật Nguyên - 2A202603937
- **Phần tôi đã đóng góp:** Xây dựng bảng phân công công việc 5 vị trí (`ngay-03/phan-cong-nhom-5-nguoi.md`), hoàn thiện phiếu kiểm tra nhanh Ca 2 Citigroup (`ngay-03/ca-2-lineage.md`), chuẩn hóa 3 thuật ngữ nghiệp vụ trong `capstone/thuat-ngu.md` (*Chuyến hoàn thành*, *Doanh thu theo kênh*, *Chuyến đã thanh toán ròng*) giải quyết xung đột 5.083/4.894/5.247, xây dựng Data Contract định lượng cho bảng `chuyen_di` (`capstone/catalog/hop-dong-chuyen-di.md`), cập nhật mục phân công trong `ngay-03/lab-catalog.md` và đồng bộ dữ liệu Nghiệp vụ 1 trên `docs/lab/lab-ngay-3.html`.
- **Điều tôi học được:** Hiểu rõ ranh giới trách nhiệm giữa Owner nghiệp vụ, Steward và Custodian (Data Engineering/IT); nắm nguyên tắc thuật ngữ dùng chung liên khối phải do một chức danh thay mặt Hội đồng dữ liệu ký (không ghi "hội đồng"), và cách chuyển hóa cam kết chất lượng dữ liệu thành ngưỡng bằng số kèm thời hạn báo trước kiểm tra tự động được qua `labkit`.

### @AnK17-UIT

- **Phần tôi đã đóng góp:** Đảm nhận vai trò Quan sát viên & Điều phối (Vị trí 5): kiểm tra đối chiếu các Pull Request của thành viên (`PR #1`, `PR #2`, phần đã merge trên `main`) theo 3 lỗi cấm của `RUBRIC.md`, cập nhật bảng phân công 5 thành viên trong `TEAM.md` và `ngay-03/lab-catalog.md`, chấm Phiếu chấm quan sát viên (`90/100`, nêu rõ mục còn chờ gom từ Kỹ thuật 1 & PR #1), và hoàn thiện hai phiếu kiểm tra nhanh `ngay-03/ca-1-thuat-ngu.md`, `ngay-03/ca-3-du-lieu-chu.md`.
- **Điều tôi học được:** Nắm vững vai trò kiểm soát chất lượng độc lập của quan sát viên: phân biệt rõ owner nghiệp vụ với custodian (IT/Data Engineering), cách đối chiếu giữa lineage vẽ tay và lineage tự động để không bỏ sót bước ngoài SQL, và tầm quan trọng của bằng chứng truy được kèm ngưỡng định lượng khi nghiệm thu bài nộp.

### @Jay-Gabriel

- **Phần tôi đã đóng góp:** Đảm nhận Vị trí 1 · Kỹ thuật (Pipeline & Lineage tự động): kiểm tra môi trường và chạy pipeline giả lập (`check_setup.py`, `scripts/chay_pipeline.py`), chạy phân tích tác động xuôi dòng từ `thanh_toan` (`scripts/lineage.py --tac-dong thanh_toan`) và trích xuất lineage tự động (`scripts/lineage.py --ghi`), đối chiếu và ghi nhận điểm khác biệt giữa lineage tự động và lineage vẽ tay trong `capstone/catalog/lineage-tu-dong.md`, hoàn thiện mục `Glossary & catalog` trong `capstone/van-hanh/charter-v0.md` và cập nhật bảng đánh giá `capstone/van-hanh/muc-truong-thanh.md`, đồng thời đảm nhận vai trò Dẫn ở Ca 2 (Citigroup) và Phản biện ở Ca 1, Ca 3.
- **Điều tôi học được:** Hiểu rõ sự khác biệt giữa lineage kỹ thuật (trích xuất tự động từ SQL) và lineage nghiệp vụ (bao gồm cả các bước ngoài SQL như ứng dụng ghi trực tiếp vào bảng `chuyen_di`), cách kết hợp lineage với catalog có owner nghiệp vụ để truy vết tác động báo cáo trong Ca Citigroup, và cách đặt chỉ số đo độ phủ đi kèm biện pháp chống "làm đẹp" số liệu khi vận hành catalog.

### @ten-github

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
