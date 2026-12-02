# Mức trưởng thành governance của CaseCo · Nhóm NhungAnhChang3ChanPlus

> Chép điểm nhóm đã chấm ở Ngày 2 rồi cập nhật dòng **Metadata và glossary** theo [handout 08](../../docs/handouts/08-exit-ticket-va-reflection.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"). Ngày 3 kiểm bằng chứng của dòng Metadata và glossary trong repo này; các dòng khác ghi đường dẫn ở repo Ngày 2.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 3 | repo Ngày 2: `capstone/van-hanh/ban-do-vai-tro.md`, `capstone/van-hanh/raci.md` | Rà soát lại RACI khi mở rộng thêm mảng chất lượng dữ liệu và bảo vệ dữ liệu cá nhân. |
| Cơ quan và quyết định | 3 | repo Ngày 2: `capstone/van-hanh/so-do-governance.md`, `capstone/quyet-dinh/0002.md`, `capstone/quyet-dinh/0003.md` | Duy trì nhịp họp Hội đồng dữ liệu 2 tuần/lần và ghi nhận mọi thay đổi định nghĩa/hợp đồng vào sổ quyết định. |
| Chính sách và tiêu chuẩn | 2 | repo Ngày 2: `capstone/van-hanh/so-do-governance.md`; `capstone/catalog/hop-dong-chuyen-di.md` | Bổ sung các tiêu chuẩn chất lượng định lượng và quy trình kiểm tra tự động ở Ngày 4 và Ngày 6. |
| Metadata và glossary | 3 | `capstone/catalog/README.md`, `capstone/thuat-ngu.md`, `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, `capstone/catalog/lineage-tu-dong.md`, `capstone/catalog/hop-dong-chuyen-di.md`, `capstone/van-hanh/charter-v0.md` | Hoàn thiện đủ >= 10 thuật ngữ trong `capstone/thuat-ngu.md` và hoàn thành `capstone/catalog/golden-record-tai-xe.md` để đạt mức 4 theo Handout 08. |
| Chất lượng dữ liệu | 1 | Chưa có bộ quy tắc kiểm tra tự động chạy hằng đêm (sẽ xây ở Ngày 4; hiện mới phát hiện thủ công lỗi `don_vi` của `HK02` tại `ngay-03/lab-catalog.md`) | Xây dựng quy tắc kiểm tra tự động đơn vị tiền (`don_vi = 'VND'`) và độ đầy đủ dữ liệu ở Ngày 4. |
| Bảo vệ dữ liệu cá nhân | 1 | Đã gắn nhãn cột Dữ liệu cá nhân (`Có`/`Không`) trong `capstone/catalog/README.md`, chưa có quy trình phân loại và kiểm soát truy cập toàn diện (sẽ xây ở Ngày 5–6) | Thiết lập phân loại dữ liệu, kiểm soát truy cập theo mục đích và quy trình tuân thủ Luật 91/2025 ở Ngày 5–6. |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Nhóm muốn ưu tiên nâng chiều **Chất lượng dữ liệu** (từ mức 1 lên mức 3–4), vì sự cố lỗi đơn vị tiền tệ `nghin_VND` của đối tác `HK02` trong Lab 3 cho thấy chỉ cần thiếu một kiểm tra tự động ở khâu đầu vào/biến đổi thì dù có đủ catalog và dashboard, doanh thu theo kênh vẫn bị tính sai 18,9% và kéo theo phân bổ sai ngân sách marketing.
