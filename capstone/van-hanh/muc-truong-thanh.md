# Mức trưởng thành governance của CaseCo · Nhóm NhungAnhChang3ChanPlus

> Chép điểm nhóm đã chấm ở Ngày 2 rồi cập nhật dòng **Metadata và glossary** theo [handout 08](../../docs/handouts/08-exit-ticket-va-reflection.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"). Ngày 3 kiểm bằng chứng của dòng Metadata và glossary trong repo này; các dòng khác ghi đường dẫn ở repo Ngày 2.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `ngay-02/lab-hoi-dong.md` (repo Ngày 2) | Chốt bảng RACI tổng thể cho mọi bộ dữ liệu CaseCo trong `capstone/van-hanh/charter-v0.md` vào Ngày 12. |
| Cơ quan và quyết định | 2 | `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`; `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md` (repo Ngày 2) | Duy trì ghi nhận các thay đổi hợp đồng dữ liệu và ngoại lệ chất lượng vào sổ quyết định của Hội đồng dữ liệu. |
| Chính sách và tiêu chuẩn | 1 | Chưa có file chuẩn hóa trong repo Ngày 2 | Hoàn thiện bộ chính sách và tiêu chuẩn chất lượng, kiểm soát thay đổi schema/đơn vị ở các buổi tiếp theo. |
| Metadata và glossary | 4 | `capstone/catalog/README.md`, `capstone/thuat-ngu.md`, `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, `capstone/catalog/lineage-tu-dong.md`, `capstone/catalog/golden-record-tai-xe.md`, `capstone/catalog/hop-dong-chuyen-di.md`, `capstone/van-hanh/charter-v0.md` | Bổ sung hợp đồng dữ liệu kiểm tra tự động cho bảng `thanh_toan` (ràng buộc `don_vi = 'VND'`) và theo dõi tỷ lệ dùng catalog thực tế để tiến tới mức 5. |
| Chất lượng dữ liệu | 1 | Chưa có bộ quy tắc kiểm tra tự động chạy hằng đêm (chuẩn bị chuyển sang Ngày 4; mới phát hiện lỗi `don_vi` của `HK02` và 98 giao dịch hoàn tiền tại `ngay-03/lab-catalog.md`) | Xây dựng quy tắc kiểm tra tự động đơn vị tiền (`don_vi = 'VND'`), loại trừ hoàn tiền và ngưỡng chất lượng theo `hop-dong-chuyen-di.md` ở Ngày 4. |
| Bảo vệ dữ liệu cá nhân | 2 | `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md` (repo Ngày 2); cột Dữ liệu cá nhân (`Có`/`Không`) trong `capstone/catalog/README.md` | Rà soát danh mục trường PII trên `chuyen_di`, `stg_chuyen_di` và 3 bảng `tai_xe_*` để áp dụng kiểm soát bảo vệ dữ liệu cá nhân ở Ngày 5–6 theo Luật 91/2025. |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Nhóm muốn ưu tiên nâng chiều **Chất lượng dữ liệu** (từ mức 1 lên mức 3–4), vì sự cố lỗi đơn vị tiền tệ `nghin_VND` của đối tác `HK02` (và 98 giao dịch hoàn tiền chưa lọc) trong Lab 3 cho thấy dù đã có Catalog 11 bảng, 10 thuật ngữ chuẩn và Lineage đầy đủ, chỉ cần thiếu một kiểm tra tự động ở khâu đầu vào/biến đổi thì doanh thu theo kênh vẫn bị tính sai 18,9% và kéo theo phân bổ sai ngân sách marketing.
