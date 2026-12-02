# Phân công công việc nhóm 5 người · Lab Day 03 (`NhungAnhChang3ChanPlus`)

> Tài liệu phân chia công việc cho 5 thành viên của nhóm `NhungAnhChang3ChanPlus`, đồng bộ với `TEAM.md` và `ngay-03/lab-catalog.md`.

## 1. Bảng phân công tổng quan 5 vị trí

| Vị trí | Người phụ trách (Tên GitHub) | Mảng | File sở hữu chính | Nhiệm vụ cuối buổi Lab 3 | Nhiệm vụ trước Day 4 |
|---|---|---|---|---|---|
| **Vị trí 1** | Jay-Gabriel | Kỹ thuật 1 | `capstone/catalog/lineage-tu-dong.md`, `capstone/van-hanh/charter-v0.md`, `capstone/van-hanh/muc-truong-thanh.md`, Câu 1/2/4 `ngay-03/lab-catalog.md` | Chạy `check_setup.py`, `chay_pipeline.py`, `lineage.py --tac-dong thanh_toan` và `--ghi`; đối chiếu lineage; chạy `py -m labkit` và đẩy lên `main`. | Chạy lại `lineage.py --ghi`, cập nhật `charter-v0.md` và `muc-truong-thanh.md`, kiểm tra đạt `py -m labkit --ngay-4`. |
| **Vị trí 2** | thbao4545 | Kỹ thuật 2 | `du-lieu/sql/*` (chỉ đọc để điều tra), Câu 3 `ngay-03/lab-catalog.md` | Đọc `du-lieu/sql/01..05` và `phan-tich/`; đối chiếu `du-lieu/raw/*.csv` tìm bằng chứng phân biệt lỗi dữ liệu vs dao động thật; giữ SQL gốc sạch trước khi nộp. | Rà dữ liệu 3 bảng `tai_xe_*` và các mã trùng `-B` làm bằng chứng cho `golden-record-tai-xe.md`. |
| **Vị trí 3** | double-n-021 | Nghiệp vụ 1 | `capstone/thuat-ngu.md`, `capstone/catalog/hop-dong-chuyen-di.md` | Viết 2 thuật ngữ ("Chuyến hoàn thành", "Doanh thu theo kênh") và hợp đồng `chuyen_di` có đơn vị, ngưỡng số, số ngày báo trước, đủ 4 bên dùng. | Mở rộng `capstone/thuat-ngu.md` lên tối thiểu 10 thuật ngữ đạt chuẩn và bỏ toàn bộ tag `[AI, chưa duyệt]`. |
| **Vị trí 4** | Hung-341 | Nghiệp vụ 2 | `capstone/catalog/README.md`, `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, `capstone/catalog/golden-record-tai-xe.md` | Điền >= 8 dòng đường đi doanh thu trong Catalog (Owner nghiệp vụ, PII `Có`/`Không`, CDE); vẽ Mermaid lineage tay + bảng biến đổi + phân tích tác động. | Hoàn thiện đủ 11 dòng Catalog (gồm 3 bảng `tai_xe_*`) và hoàn thành `capstone/catalog/golden-record-tai-xe.md`. |
| **Vị trí 5** | AnK17-UIT | Quan sát viên & Điều phối | `ngay-03/lab-catalog.md` (Phân công & Phiếu chấm), `ngay-03/ca-{1,2,3}-*.md`, `TEAM.md` | Giữ nhịp 45 phút theo `CHECKPOINTS.md`, kiểm soát 3 lỗi cấm `RUBRIC.md`, chấm điểm `0`/`10`/`20`, gom 3 file ca thảo luận và điều phối Demo 2 phút. | Rà soát tổng thể 9 file nhóm đạt chuẩn `RUBRIC.md` trước khi chạy `py -m labkit --ngay-4`. |

---

## 2. Chi tiết từng bước cần làm cho từng vị trí

### Vị trí 1 · Kỹ thuật 1 (Pipeline, Lineage tự động & Kiểm tra `labkit`)

**Người nhận (Tên GitHub):** Jay-Gabriel

| Bước | Khung giờ | Việc cần làm chi tiết | File / Lệnh thao tác | Đầu ra bàn giao |
|---:|---|---|---|---|
| 1 | 12:00–12:03 | Bật UTF-8 trên PowerShell, kiểm tra môi trường và chạy pipeline đầu tiên; gửi ảnh/bảng output dashboard doanh thu + 3 kết quả `phan-tich/` cho cả nhóm. | `$env:PYTHONUTF8 = "1"`, `py check_setup.py`, `py scripts/chay_pipeline.py` | Báo `Sẵn sàng`, có số liệu tuần giảm ~18% và bảng `phan_bo_ngan_sach`. |
| 2 | 12:03–12:12 | Đối chiếu kết quả 3 truy vấn `dinh-nghia-{a,b,c}.sql` trong terminal, gửi giải thích vì sao có 3 con số `5.083`, `4.894`, `5.247` để hỗ trợ Vị trí 3. | Output của `py scripts/chay_pipeline.py` | Số liệu đối chiếu cho thuật ngữ "Chuyến hoàn thành". |
| 3 | 12:12–12:27 | Chạy phân tích tác động xuôi dòng từ `thanh_toan` và sinh file lineage tự động; gửi danh sách bảng ảnh hưởng và cảnh báo thiếu catalog (nếu có) cho Vị trí 4. | `py scripts/lineage.py --tac-dong thanh_toan`, `py scripts/lineage.py --ghi` | File `capstone/catalog/lineage-tu-dong.md` và danh sách bảng hạ nguồn. |
| 4 | 12:27–12:39 | Điền Câu 1, Câu 2, Câu 4 phần Kỹ thuật trong `ngay-03/lab-catalog.md`; điền mục `Kết quả của mảng kỹ thuật` và ghi >= 1 khác biệt giữa lineage tự động vs vẽ tay. | `ngay-03/lab-catalog.md`, `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, `lineage-tu-dong.md` | Câu trả lời kỹ thuật rõ bảng/số liệu và lý do khác biệt lineage. |
| 5 | 12:39–12:45 | Tập hợp 5 file Lab 3 từ Vị trí 3, 4, 5; chạy kiểm tra tự động cuối buổi, xử lý toàn bộ dòng `[LỖI]` / `[THIẾU]`, commit và push lên nhánh `main` của fork. | `py -m labkit` | Terminal báo `Sẵn sàng nộp`, nhánh `main` cập nhật đủ 5 file + 3 file ca. |
| 6 | Trước Day 4 | Chạy lại lineage tự động sau khi rà SQL gốc; cập nhật mục `Glossary & catalog` trong charter và dòng `Metadata và glossary` trong bảng trưởng thành; kiểm tra cuối cùng trước Day 4. | `py scripts/lineage.py --ghi`, `capstone/van-hanh/charter-v0.md`, `muc-truong-thanh.md`, `py -m labkit --ngay-4` | Terminal báo `Sẵn sàng nộp` cho mốc `--ngay-4`. |

---

### Vị trí 2 · Kỹ thuật 2 (Điều tra SQL & Bằng chứng lỗi ~18%)

**Người nhận (Tên GitHub):** thbao4545

| Bước | Khung giờ | Việc cần làm chi tiết | File / Lệnh thao tác | Đầu ra bàn giao |
|---:|---|---|---|---|
| 1 | 12:00–12:03 | Mở đọc cấu trúc 5 file SQL của pipeline và 3 file truy vấn định nghĩa trong thư mục phân tích. | `du-lieu/sql/01..05_*.sql`, `du-lieu/sql/phan-tich/dinh-nghia-{a,b,c}.sql` | Nắm toàn bộ luồng bảng và bộ lọc của pipeline. |
| 2 | 12:03–12:12 | Đọc `01_stg_chuyen_di.sql` và `phan-tich/dinh-nghia-{a,b,c}.sql`; xác định rõ mỗi cách đếm đang dùng sự kiện nào, cột thời gian nào, bảng nguồn nào. | `du-lieu/sql/01_stg_chuyen_di.sql`, `phan-tich/*.sql` | Bảng tóm tắt sự kiện, mốc thời gian, nguồn cho Vị trí 3 viết Glossary. |
| 3 | 12:12–12:27 | Đọc `02_stg_thanh_toan.sql` -> `05_phan_bo_ngan_sach.sql`; liệt kê chính xác phép join, lọc, quy đổi/tổng hợp nào có khả năng làm thay đổi con số doanh thu. | `du-lieu/sql/02..05_*.sql` | Danh sách bước biến đổi làm đổi số gửi Vị trí 4 điền bảng Lineage. |
| 4 | 12:27–12:39 | Tách dữ liệu theo kênh, đối tác, đơn vị (`don_vi`) và so sánh số chuyến vs doanh thu trong `du-lieu/raw/thanh_toan.csv` và `chuyen_di.csv`; kết luận mức giảm nào là lỗi dữ liệu, mức nào là dao động thật kèm bằng chứng cụ thể. | `du-lieu/raw/thanh_toan.csv`, `chuyen_di.csv`, `ngay-03/lab-catalog.md` (Câu 3) | Kết luận Câu 3 kèm bằng chứng truy được tới file SQL, tên cột, dòng dữ liệu. |
| 5 | 12:39–12:45 | Kiểm tra `git status`; nếu có sửa thử SQL để test thì bắt buộc trả lại bản gốc trước khi chốt bài. | `git checkout du-lieu/sql/` | Thư mục `du-lieu/sql/` nguyên bản gốc 100%. |
| 6 | Trước Day 4 | Kiểm tra dữ liệu thực tế trong 3 file tài xế và liệt kê các bản ghi trùng đuôi `-B`, trường nào hay lệch giữa 3 hệ thống. | `du-lieu/raw/tai_xe_ung_dung.csv`, `tai_xe_ho_so.csv`, `tai_xe_thanh_toan.csv` | Bằng chứng trùng `-B` và độ tin cậy nguồn cho Vị trí 4 viết `golden-record-tai-xe.md`. |

---

### Vị trí 3 · Nghiệp vụ 1 (Business Glossary & Data Contract)

**Người nhận (Tên GitHub):** double-n-021

| Bước | Khung giờ | Việc cần làm chi tiết | File / Lệnh thao tác | Đầu ra bàn giao |
|---:|---|---|---|---|
| 1 | 12:00–12:03 | Mở giao diện lab trên trình duyệt; đọc nhanh chuẩn định nghĩa Glossary và cấu trúc Data Contract. | `docs/lab/lab-ngay-3.html`, `docs/handouts/03-dinh-dang-glossary.md`, `06-data-contract.md` | Sẵn sàng workspace nhập liệu mảng nghiệp vụ. |
| 2 | 12:03–12:12 | Dựa trên thông tin từ Vị trí 1 & 2, soạn 2 thuật ngữ "Chuyến hoàn thành" và "Doanh thu theo kênh": đủ Sự kiện, Khoảng thời gian, Hệ thống nguồn, Không tính, Steward và Người duyệt là **1 chức danh đúng tầng** (không ghi "hội đồng"). | `capstone/thuat-ngu.md` (hoặc xuất từ `lab-ngay-3.html`) | 2 dòng thuật ngữ hoàn chỉnh trong `capstone/thuat-ngu.md`. |
| 3 | 12:12–12:27 | Thống nhất với Vị trí 4 về danh sách chức danh Owner nghiệp vụ (tuyệt đối tránh DE/IT/tên phòng ban) và các cột CDE trọng yếu. | `capstone/catalog/README.md` | Danh sách Owner và CDE nhất quán giữa Glossary và Catalog. |
| 4 | 12:27–12:39 | Viết Data Contract cho bảng `chuyen_di`: Owner (bên tạo), Phiên bản, Ngày hiệu lực, ý nghĩa đủ 9 trường (đặc biệt `gia_cuoc_vnd`), các quy tắc chất lượng có **ngưỡng bằng con số + cách đo**, `Báo trước (ngày)` là con số, điền đủ 4 bên dùng và người nhận thông báo. | `capstone/catalog/hop-dong-chuyen-di.md` | Hợp đồng `chuyen_di` có điều khoản kiểm tra định lượng được. |
| 5 | 12:39–12:45 | Xuất Markdown từ trang lab, tự soát xóa hết ký tự `…`, không để sót mô tả `[AI, chưa duyệt]`, gửi 2 file cho Vị trí 1 chạy `py -m labkit`. | `capstone/thuat-ngu.md`, `capstone/catalog/hop-dong-chuyen-di.md` | Hai file sạch format, pass toàn bộ check của `labkit`. |
| 6 | Trước Day 4 | Mở rộng `capstone/thuat-ngu.md` lên **ít nhất 10 thuật ngữ** (ví dụ: tỷ lệ hủy, chuyến đối tác, tài xế hoạt động, giá cước, doanh thu thuần...), mỗi thuật ngữ điền đủ mọi cột bắt buộc. | `capstone/thuat-ngu.md` | >= 10 thuật ngữ đạt chuẩn `labkit --ngay-4`. |

---

### Vị trí 4 · Nghiệp vụ 2 (Data Catalog 11 bảng & Lineage vẽ tay)

**Người nhận (Tên GitHub):** Hung-341

| Bước | Khung giờ | Việc cần làm chi tiết | File / Lệnh thao tác | Đầu ra bàn giao |
|---:|---|---|---|---|
| 1 | 12:00–12:03 | Mở `docs/lab/lab-ngay-3.html` và đọc handout hướng dẫn Catalog & Lineage. | `docs/lab/lab-ngay-3.html`, `docs/handouts/04-catalog-va-lineage.md` | Nắm quy tắc đặt tên 11 bộ dữ liệu gốc (không xóa dòng mẫu). |
| 2 | 12:03–12:12 | Kiểm tra đủ 11 tên bộ dữ liệu `snake_case` trong `capstone/catalog/README.md`; thống nhất phân vai Owner (chức danh nghiệp vụ) vs Steward vs Custodian (DE/IT). | `capstone/catalog/README.md` | Bảng khung 11 bộ dữ liệu giữ nguyên chuẩn tên. |
| 3 | 12:12–12:27 | Điền ít nhất 8 dòng đường đi doanh thu trong Catalog: Mô tả (đã duyệt, không để `[AI, chưa duyệt]`), Owner nghiệp vụ, Steward, Custodian, cột `Dữ liệu cá nhân` ghi đúng `Có` hoặc `Không`, cột `CDE`. | `capstone/catalog/README.md` | >= 8 dòng Catalog đầy đủ (không trùng Owner với Custodian). |
| 4 | 12:12–12:39 | Vẽ sơ đồ `mermaid` lineage vẽ tay trong `lineage-doanh-thu-theo-kenh.md` (tên node khớp 100% Catalog, thể hiện cả bước ngoài SQL); điền bảng các bước biến đổi và mục `Phân tích tác động` (lấy danh sách bảng từ Vị trí 1 + tra Owner trong Catalog). | `capstone/catalog/lineage-doanh-thu-theo-kenh.md` | Sơ đồ vẽ tay >= 3 cạnh, bảng bước đầy đủ, xóa hết `(chưa ...)`. |
| 5 | 12:39–12:45 | Phối hợp Vị trí 1 đối chiếu lineage vẽ tay với `lineage-tu-dong.md`, ghi ít nhất 1 khác biệt kèm lý do; gửi file cho Vị trí 1 chạy `py -m labkit`. | `capstone/catalog/lineage-doanh-thu-theo-kenh.md` | Đạt đủ tiêu chí đối chiếu trước khi nộp mốc cuối buổi. |
| 6 | Trước Day 4 | Hoàn thiện nốt 3 dòng bảng tài xế (`tai_xe_*`) trong Catalog; soạn `golden-record-tai-xe.md` (Owner nghiệp vụ, Steward, mỗi trường có 2 nguồn ưu tiên khác nhau, luật xử lý mâu thuẫn, quy tắc gộp mã `-B` dựa trên dữ liệu từ Vị trí 2). | `capstone/catalog/README.md`, `capstone/catalog/golden-record-tai-xe.md` | Catalog đủ 11/11 dòng và Golden Record pass `labkit --ngay-4`. |

---

### Vị trí 5 · Quan sát viên & Điều phối Demo

**Người nhận (Tên GitHub):** AnK17-UIT

| Bước | Khung giờ | Việc cần làm chi tiết | File / Lệnh thao tác | Đầu ra bàn giao |
|---:|---|---|---|---|
| 1 | 12:00–12:03 | Ghi tên GitHub của 5 thành viên vào `TEAM.md` và điền bảng Phân công trong `ngay-03/lab-catalog.md`; bấm giờ bắt đầu 45 phút theo `CHECKPOINTS.md`. | `TEAM.md`, `ngay-03/lab-catalog.md` | Bảng phân công hoàn chỉnh ngay phút thứ 3. |
| 2 | 12:03–12:27 | Nhắc chuyển chặng đúng giờ (12:12, 12:27); kiểm tra bảng xoay vai 3 ca trong `TEAM.md` và rà soát 3 file kiểm tra nhanh sau các ca thảo luận. | `TEAM.md`, `ngay-03/ca-1-thuat-ngu.md`, `ca-2-lineage.md`, `ca-3-du-lieu-chu.md` | 3 file ca thảo luận đầy đủ, đúng định dạng nộp kèm fork. |
| 3 | 12:27–12:39 | Soát chéo toàn bộ file của Vị trí 3 & 4 theo 3 lỗi cấm trong `RUBRIC.md`: không để DE/IT/phòng ban làm Owner, định nghĩa có khoảng thời gian, hợp đồng có đơn vị + ngưỡng số + số ngày báo trước. | `RUBRIC.md` | Danh sách điểm cần sửa ngay trước khi xuất file. |
| 4 | 12:39–12:45 | Chấm 5 tiêu chí vào mục `Phiếu chấm của quan sát viên` trong `ngay-03/lab-catalog.md` (chỉ dùng điểm `0`, `10` hoặc `20`, tính đúng `Tổng` dạng `X/100`); nếu < 60 điểm yêu cầu nhóm sửa ngay trước khi đẩy `main`. | `ngay-03/lab-catalog.md` | Phiếu chấm hợp lệ với `labkit`, tổng điểm >= 60/100. |
| 5 | 12:45–13:00 | Chủ trì phần Demo 2 phút (hoặc điều phối người nói): trình bày trực tiếp bằng cách trỏ vào file trên fork của nhóm (mức giảm nào là lỗi dữ liệu, bằng chứng truy xuất, Owner nào cần được báo). | Nhánh `main` trên fork GitHub của nhóm | Phần Demo 2 phút đúng trọng tâm, có bằng chứng trực tiếp trên repo. |
| 6 | Trước Day 4 | Rà soát toàn bộ 9 file nhóm trước deadline Day 4, đảm bảo mỗi thành viên đã tự điền mục `INDIVIDUAL` trong `TEAM.md` và nộp bài viết cá nhân <= 500 chữ trên LMS. | Toàn repo + LMS | Hoàn tất đầy đủ cả mốc nhóm và mốc cá nhân. |

---

## 3. Ma trận sở hữu file (File Ownership Matrix)

### 3.1. Mốc cuối buổi (kiểm tra bằng `py -m labkit`)

| File cần nộp | Vị trí phụ trách | Người phụ trách (Tên GitHub) | Người phối hợp / Review | Nhánh đề xuất (nếu tách nhánh) | Yêu cầu bắt buộc của `labkit` |
|---|---|---|---|---|---|
| `capstone/thuat-ngu.md` | Vị trí 3 | double-n-021 | Vị trí 2, Vị trí 5 | `feat/glossary-contract` | >= 2 thuật ngữ; đủ Sự kiện, Khoảng thời gian, Nguồn, Steward, Người duyệt (không ghi "hội đồng"). |
| `capstone/catalog/hop-dong-chuyen-di.md` | Vị trí 3 | double-n-021 | Vị trí 4, Vị trí 5 | `feat/glossary-contract` | Owner nghiệp vụ; đủ ý nghĩa 9 trường; ngưỡng chất lượng chứa chữ số; `Báo trước (ngày)` là con số; đủ 4 bên dùng. |
| `capstone/catalog/README.md` | Vị trí 4 | Hung-341 | Vị trí 3, Vị trí 5 | `feat/catalog-lineage-tay` | Không xóa 11 dòng gốc; cuối buổi >= 8 dòng đường đi doanh thu có Owner nghiệp vụ; PII chỉ ghi `Có` hoặc `Không`. |
| `capstone/catalog/lineage-doanh-thu-theo-kenh.md` | Vị trí 4 | Hung-341 | Vị trí 1, Vị trí 2 | `feat/catalog-lineage-tay` | >= 3 cạnh Mermaid khớp tên trong Catalog; đủ bảng Bước; không còn `(chưa ...)` ở Phân tích tác động; có gạch đầu dòng kết quả kỹ thuật. |
| `ngay-03/lab-catalog.md` | Vị trí 5 | AnK17-UIT | Vị trí 1, Vị trí 2 | `feat/lab-catalog-ca` | Đủ bảng Phân công; đủ 4 câu kỹ thuật dạng bullet; điểm từng tiêu chí là `0`/`10`/`20`, dòng `Tổng` dạng `X/100`. |
| `ngay-03/ca-1-thuat-ngu.md` | Vị trí 5 (điều phối) | AnK17-UIT | Cả nhóm | `feat/lab-catalog-ca` | Nộp kèm fork (không chấm điểm). |
| `ngay-03/ca-2-lineage.md` | Vị trí 3 (ghi) & Vị trí 5 | double-n-021 | Cả nhóm | `feat/ca2-nv1-draft` | Nộp kèm fork (không chấm điểm). |
| `ngay-03/ca-3-du-lieu-chu.md` | Vị trí 5 (điều phối) | AnK17-UIT | Cả nhóm | `feat/lab-catalog-ca` | Nộp kèm fork (không chấm điểm). |
| `TEAM.md` | Vị trí 5 & Vị trí 1 | AnK17-UIT | Cả 5 thành viên | `docs/phan-cong-5-nguoi` | Dùng tên GitHub thật; điền bảng vai 3 ca và mục `INDIVIDUAL`. |

### 3.2. Mốc trước buổi Ngày 4 (kiểm tra bằng `py -m labkit --ngay-4`)

| Đầu việc / File | Vị trí phụ trách | Người phụ trách (Tên GitHub) | Người phối hợp | Yêu cầu bắt buộc của `labkit --ngay-4` & `RUBRIC.md` |
|---|---|---|---|---|
| `capstone/thuat-ngu.md` | Vị trí 3 | double-n-021 | Vị trí 4 | Mở rộng lên **tối thiểu 10 thuật ngữ** đủ mọi cột, bỏ hết `[AI, chưa duyệt]`. |
| `capstone/catalog/README.md` | Vị trí 4 | Hung-341 | Vị trí 3, Vị trí 2 | Hoàn thiện **đủ 11/11 dòng** (bao gồm 3 dòng `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`). |
| `capstone/catalog/golden-record-tai-xe.md` | Vị trí 4 | Hung-341 | Vị trí 2 | Có Owner nghiệp vụ, Steward; mỗi trường có 2 nguồn ưu tiên khác nhau + luật mâu thuẫn + luật gộp mã trùng `-B`. |
| `capstone/catalog/lineage-tu-dong.md` | Vị trí 1 | Jay-Gabriel | Vị trí 4 | Sinh bằng `py scripts/lineage.py --ghi` từ SQL gốc; ghi >= 1 điểm khác biệt với lineage vẽ tay kèm lý do. |
| `capstone/van-hanh/charter-v0.md` | Vị trí 1 | Jay-Gabriel | Vị trí 5 | Điền đủ 7 gạch đầu dòng mục `Glossary & catalog` (lấy baseline từ `py -m labkit`), không còn ký tự `…`. |
| `capstone/van-hanh/muc-truong-thanh.md` | Vị trí 1 | Jay-Gabriel | Vị trí 5 | Đủ 6 chiều (điểm 1–5); chiều `Metadata và glossary` nếu >= 2 phải dẫn tới file có thật trong repo này. |
| **Bài viết cá nhân (LMS)** | Từng cá nhân tự làm | Cả 5 thành viên (nộp riêng) | Không nộp qua repo | Tối đa 500 chữ + 1 hình lineage (<= 6 bước); 4 phần (25% / 30% / 25% / 20%); ẩn danh dữ liệu mật/PII. |

---

## 4. Quy tắc phối hợp, 3 lỗi cấm & Bộ lệnh PowerShell

### Quy tắc tránh xung đột Git
1. Mỗi file chỉ do **1 File Owner** chỉnh sửa trực tiếp trong cùng thời điểm.
2. Không sửa vĩnh viễn `du-lieu/sql/`; nếu thử nghiệm SQL phải khôi phục bằng `git checkout du-lieu/sql/` trước khi chạy `lineage.py --ghi` và nộp bài.
3. Với `ngay-03/lab-catalog.md`, Vị trí 3/4 nếu xuất file từ `docs/lab/lab-ngay-3.html` thì bàn giao bản xuất cho Vị trí 1 (điền Câu 1–4) và Vị trí 5 (điền Phiếu chấm) ở phút 12:39–12:45 để tránh ghi đè lẫn nhau.

### Ba lỗi bị trừ ở mọi bài (`RUBRIC.md`)
1. **Owner là Data Engineering, IT, CNTT, DE hoặc tên phòng ban/tập thể:** Owner phải là **một chức danh nghiệp vụ** chịu trách nhiệm về ý nghĩa và cách dùng dữ liệu; người duyệt thuật ngữ liên khối không được ghi `"Hội đồng"`.
2. **Định nghĩa thiếu khoảng thời gian hoặc sự kiện/nguồn:** Phải nêu rõ tính theo mốc nào (`dat_luc`, `ket_thuc_luc`, thời điểm thanh toán...) và trong khoảng thời gian nào.
3. **Ngưỡng chất lượng không có con số:** Mọi quy tắc trong `hop-dong-chuyen-di.md` phải có ngưỡng định lượng bằng số và `Báo trước (ngày)` là số ngày cụ thể.

### Bộ lệnh kiểm tra chuẩn trên Windows PowerShell (chạy từ gốc repo)

```powershell
$env:PYTHONUTF8 = "1"
py check_setup.py
py scripts/chay_pipeline.py
py scripts/lineage.py --tac-dong thanh_toan
py scripts/lineage.py --ghi
py -m labkit            # Kiểm tra mốc cuối buổi Lab 3
py -m labkit --ngay-4   # Kiểm tra mốc trước buổi Ngày 4
```
