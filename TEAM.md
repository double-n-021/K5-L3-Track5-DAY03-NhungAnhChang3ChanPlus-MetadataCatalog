# TEAM · Track 5 · Day 03

- **Tên nhóm:** NhungAnhChang3ChanPlus
- **Lớp:** L3 - Track 5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | thbao4545 | Từ Huy Bảo | 2A202604021 | Vị trí 1 · Kỹ thuật 1 (Pipeline, Lineage tự động & `labkit`) | Cuối buổi: setup môi trường (`check_setup.py`), chạy `chay_pipeline.py`, `lineage.py --tac-dong thanh_toan` và `--ghi`; phối hợp trả lời Câu 1–4 trong `ngay-03/lab-catalog.md`; điền `Kết quả của mảng kỹ thuật` & đối chiếu `lineage-tu-dong.md`; chạy `py -m labkit` và đẩy lên `main`. Trước Day 4: chạy lại `lineage.py --ghi`, cập nhật `charter-v0.md`, `muc-truong-thanh.md`, chạy `py -m labkit --ngay-4`. |
| 2 | Jay-Gabriel | Trần Gia Bảo | 2A202603914 | Vị trí 2 · Kỹ thuật 2 (Điều tra SQL & Bằng chứng lỗi) | Cuối buổi: đọc `du-lieu/sql/01..05` và `phan-tich/dinh-nghia-{a,b,c}.sql`; đối chiếu `du-lieu/raw/thanh_toan.csv` và `chuyen_di.csv` để tìm bằng chứng phân biệt lỗi dữ liệu vs dao động thật (Câu 3 `ngay-03/lab-catalog.md`); khôi phục SQL gốc (`git checkout du-lieu/sql/`) nếu có sửa thử. Trước Day 4: rà 3 bảng `tai_xe_*` và mã trùng `-B` cho `golden-record-tai-xe.md`. |
| 3 | double-n-021 | Bùi Đặng Nhật Nguyên | 2A202603937 | Vị trí 3 · Nghiệp vụ 1 (Glossary & Data Contract) | Cuối buổi: dùng `docs/lab/lab-ngay-3.html` viết 2 thuật ngữ trong `capstone/thuat-ngu.md` ("Chuyến hoàn thành", "Doanh thu theo kênh") đủ 3 thành phần + loại trừ + steward + người duyệt đúng tầng; viết `capstone/catalog/hop-dong-chuyen-di.md` (owner nghiệp vụ, 9 trường schema, ngưỡng chất lượng bằng số, số ngày báo trước, 4 bên dùng). Trước Day 4: mở rộng `thuat-ngu.md` lên >= 10 thuật ngữ. |
| 4 | Hung-341 | Lê Gia Hưng | 2A202603706 | Vị trí 4 · Nghiệp vụ 2 (Catalog 11 bảng & Lineage tay) | Cuối buổi: điền `capstone/catalog/README.md` (>= 8 dòng đường đi doanh thu; owner nghiệp vụ, tách steward/custodian, PII `Có`/`Không`, CDE); vẽ Mermaid lineage tay + bảng biến đổi + tác động trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md` (gồm bước ngoài SQL). Trước Day 4: hoàn thiện 3 bảng tài xế và `capstone/catalog/golden-record-tai-xe.md`. |
| 5 | AnK17-UIT | Nguyễn Hoàng Gia An | 2A202603799 | Vị trí 5 · Quan sát viên & Điều phối Demo | Cuối buổi: giữ nhịp 45 phút theo `CHECKPOINTS.md`, soát chéo 3 lỗi cấm của `RUBRIC.md`, chấm 5 tiêu chí (`0`/`10`/`20` + `Tổng`) vào `ngay-03/lab-catalog.md`; điều phối điền 3 file `ngay-03/ca-{1,2,3}-*.md`; chốt bài Demo 2 phút (12:45–13:00). Trước Day 4: rà soát tổng thể 9 file nhóm đạt chuẩn `RUBRIC.md`. |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | @double-n-021 | @AnK17-UIT | @Hung-341 | @Jay-Gabriel, @thbao4545 |
| Ca 2 · Citigroup | @Jay-Gabriel | @double-n-021 | @AnK17-UIT | @Hung-341, @thbao4545 |
| Ca 3 · Target Canada | @Hung-341 | @AnK17-UIT | @thbao4545 | @double-n-021, @Jay-Gabriel |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @thbao4545

- **Họ và tên · MSSV:** Từ Huy Bảo - 2A202604021
- **Phần tôi đã đóng góp:** Đảm nhận vai trò Kỹ thuật 1 (Vị trí 1): kiểm tra môi trường Python/SQLite, chạy pipeline `scripts/chay_pipeline.py` và phân tích tác động `scripts/lineage.py --tac-dong thanh_toan`; trực tiếp điều tra dữ liệu gốc `du-lieu/raw/thanh_toan.csv` và SQL `03_doanh_thu_theo_kenh.sql` để lập bằng chứng định lượng phân biệt lỗi trộn đơn vị `nghin_VND` của `HK02` (67 giao dịch, ví dụ `TT003786`, thực tế `+2,3%`) với dao động kinh doanh thật của kênh `doanh_nghiep` (`−18,4%`) trong PR #1; tham gia phản biện ở Ca 1, Ca 2 và trình bày Ca 3.
- **Điều tôi học được:** Màn hình ETL chạy không báo lỗi kỹ thuật vẫn có thể cho ra con số sai lệch nghiêm trọng nếu thiếu kiểm soát ngữ nghĩa và đơn vị dữ liệu; chỉ khi kết hợp truy vết SQL theo đường lineage với đối chiếu dữ liệu gốc mới tách bạch được lỗi dữ liệu và biến động kinh doanh thật.

### @Jay-Gabriel

- **Họ và tên · MSSV:** Trần Gia Bảo - 2A202603914
- **Phần tôi đã đóng góp:** Đảm nhận vai trò Kỹ thuật 2 (Vị trí 2): đọc và đối chiếu toàn bộ 5 file SQL pipeline (`du-lieu/sql/01..05`) và 3 truy vấn phân tích (`dinh-nghia-{a,b,c}.sql`), xác nhận nguyên nhân chênh lệch 3 con số `5.083 / 4.894 / 5.247` và các điểm biến đổi doanh thu (gồm việc `02_stg_thanh_toan.sql` chưa lọc 98 giao dịch hoàn tiền `12.770.000` đồng), rà soát dữ liệu 3 hệ thống tài xế (`tai_xe_*.csv`) và 5 mã trùng `-B` phục vụ Golden Record; tham gia dẫn Ca 2 và phản biện ở Ca 1, Ca 3.
- **Điều tôi học được:** Hiểu sâu cách công cụ lineage tự động đọc AST/SQL chỉ nhìn thấy các cạnh `CREATE TABLE ... AS` trong file SQL và bỏ sót các bước ghi dữ liệu từ ứng dụng, nên đội kỹ thuật bắt buộc phải phối hợp cùng mảng nghiệp vụ giữ bản đồ lineage đầy đủ và không được tự ý giữ chỉnh sửa SQL khi nộp bài.

### @double-n-021

- **Họ và tên · MSSV:** Bùi Đặng Nhật Nguyên - 2A202603937
- **Phần tôi đã đóng góp:** Đảm nhận vai trò Nghiệp vụ 1 (Vị trí 3): xây dựng bảng phân công công việc 5 vị trí (`ngay-03/phan-cong-nhom-5-nguoi.md`), hoàn thiện phiếu kiểm tra nhanh Ca 2 Citigroup (`ngay-03/ca-2-lineage.md`), chuẩn hóa Business Glossary (`capstone/thuat-ngu.md`, mở rộng đủ 10 thuật ngữ chuẩn cho mốc Day 4), xây dựng Data Contract định lượng cho bảng `chuyen_di` (`capstone/catalog/hop-dong-chuyen-di.md`), đồng bộ dữ liệu Nghiệp vụ 1 trên `docs/lab/lab-ngay-3.html`; tham gia dẫn Ca 1, ghi Ca 2 và phản biện Ca 3.
- **Điều tôi học được:** Hiểu rõ ranh giới trách nhiệm giữa Owner nghiệp vụ, Steward và Custodian (Data Engineering/IT); nắm nguyên tắc thuật ngữ dùng chung liên khối phải do một chức danh thay mặt Hội đồng dữ liệu ký (không ghi "hội đồng"), và cách chuyển hóa cam kết chất lượng dữ liệu thành ngưỡng bằng số kèm thời hạn báo trước kiểm tra tự động được qua `labkit`.

### @Hung-341

- **Họ và tên · MSSV:** Lê Gia Hưng - 2A202603706
- **Phần tôi đã đóng góp:** Đảm nhận vai trò Nghiệp vụ 2 (Vị trí 4): hoàn thiện toàn bộ 11/11 dòng Data Catalog (`capstone/catalog/README.md`) tách bạch Owner nghiệp vụ, Steward, Custodian, gắn phân loại PII và CDE; xây dựng sơ đồ Lineage vẽ tay 7 cạnh (gồm cạnh ngoài SQL `su_kien_ung_dung -> chuyen_di`), bảng biến đổi 6 bước, phân tích tác động xuôi dòng và đối chiếu với `lineage-tu-dong.md` (`PR #2`); phối hợp hoàn thiện quy tắc Golden Record tài xế (`capstone/catalog/golden-record-tai-xe.md`); tham gia trình bày Ca 1, phản biện Ca 2 và dẫn Ca 3.
- **Điều tôi học được:** Catalog và Lineage trả lời hai câu hỏi bổ sung cho nhau ("của ai, ở đâu" vs "đi qua đâu, đổi ở đâu"); khi thiếu một trong hai hoặc thiếu quy tắc nguồn sự thật (Golden Record), doanh nghiệp vừa không truy được báo cáo bị ảnh hưởng vừa rơi vào xung đột dữ liệu giữa các hệ thống như Case Study Citigroup và Target Canada.

### @AnK17-UIT

- **Họ và tên · MSSV:** Nguyễn Hoàng Gia An - 2A202603799
- **Phần tôi đã đóng góp:** Đảm nhận vai trò Quan sát viên & Điều phối (Vị trí 5): kiểm tra đối chiếu các Pull Request của thành viên (`PR #1`, `PR #2`, `PR #3`) theo 3 lỗi cấm của `RUBRIC.md`, điều phối bảng phân công trong `TEAM.md` và `ngay-03/lab-catalog.md`, chấm Phiếu chấm quan sát viên (cập nhật lên `100/100` sau khi gom đủ phần Kỹ thuật), hoàn thiện hai phiếu kiểm tra nhanh `ngay-03/ca-1-thuat-ngu.md`, `ngay-03/ca-3-du-lieu-chu.md`, và tham gia hoàn thiện Charter + Bảng mức trưởng thành trước Day 4.
- **Điều tôi học được:** Nắm vững vai trò kiểm soát chất lượng độc lập của quan sát viên: phân biệt rõ owner nghiệp vụ với custodian (IT/Data Engineering), cách đối chiếu giữa lineage vẽ tay và lineage tự động để không bỏ sót bước ngoài SQL, và tầm quan trọng của bằng chứng truy được kèm ngưỡng định lượng khi nghiệm thu bài nộp.
