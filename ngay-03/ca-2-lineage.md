# Kiểm tra nhanh · Ca 2 · Citigroup (7/2024)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 2, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/citigroup-lineage.md`.

**Nhóm:** NhungAnhChang3ChanPlus
**Vai trong ca này:** dẫn `@Jay-Gabriel` · ghi `@double-n-021` · trình bày `@AnK17-UIT` · phản biện `@Hung-341`, `@thbao4545`

## 1. Catalog khác lineage ở đâu?

> Mỗi thứ trả lời câu hỏi gì? Một câu cho mỗi thứ.

- Catalog: Trả lời "có dữ liệu gì, ở đâu, của ai và nghĩa là gì" (quản lý danh mục bộ dữ liệu, định nghĩa, Owner/Steward/Custodian, dữ liệu cá nhân, CDE).
- Lineage: Trả lời "dữ liệu đi qua những bước nào, bị biến đổi ở đâu và ảnh hưởng tới báo cáo nào phía sau" (quản lý các cạnh nối, phép biến đổi và đường truy vết tác động).

## 2. Chọn phạm vi

> Nhóm chọn hướng A (từ dưới lên), B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu) hay
> C (kiểm soát bù trước)? Bắt đầu với bao nhiêu phần tử dữ liệu trọng yếu, và là những cái nào?

- Chọn **Hướng B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu - CDE)** làm trục xương sống, kết hợp lát cắt dọc Catalog–Lineage và rào chắn chuyển tiếp tạm thời có ngày hết hạn cứng (`<= 90 ngày`) cho các kỳ nộp báo cáo ngay lập tức (tránh sự chậm trễ nhiều năm của Hướng A và tránh lặp lại lỗi kiểm soát bù trừ thủ công không hiệu quả bị Fed NY chỉ ra năm 2023 của Hướng C).
- Bắt đầu với **3 nhóm báo cáo trọng yếu Làn sóng 1** gắn trực tiếp lệnh phạt Fed/OCC (báo cáo chi tiết danh mục cho vay `FR Y-14` / `Call Report`, báo cáo quản trị rủi ro thanh khoản và báo cáo tiến độ khắc phục Lệnh đồng thuận 2020), tập trung vào **10–20 phần tử dữ liệu trọng yếu (CDE)** có tác động lớn nhất tới chỉ số tuân thủ và độ lan tỏa cao (ví dụ: thông tin khoản vay đầu vào stress test, tài sản thanh khoản HQLA, chỉ số an toàn vốn).

## 3. Ai sở hữu lineage?

> Chức danh chịu trách nhiệm khi lineage sai hoặc lỗi thời.

- **Giám đốc Báo cáo Quản lý (Head of Regulatory Reporting)** là chức danh nghiệp vụ duy nhất chịu trách nhiệm giải trình (`A`) về bản đồ lineage đầu-cuối xuyên 5 hệ thống; Report Data Steward vận hành bản đồ (`R`), 5 nhóm kỹ thuật là Custodian (`R` xuất log từng nút, không làm Owner); xung đột vượt `72 giờ` hoặc chấp nhận rủi ro ngoại lệ leo thang lên **CRO (Chủ tịch Hội đồng Quản trị Dữ liệu)**.

## 4. Áp vào CaseCo: lineage doanh thu theo kênh

> Năm bước từ nguồn tới con số trên dashboard. Đánh dấu bước làm thay đổi con số và
> ghi ai cần được báo khi bước đó đổi.

| # | Bước | Đổi con số? | Báo cho ai |
| --- | --- | --- | --- |
| 1 | Nhật ký sự kiện ứng dụng (su_kien_ung_dung) | Có thể (nếu đổi tên hoặc logic ghi nhận sự kiện đặt/hủy/kết thúc) | Trưởng Data Engineering, Steward dữ liệu chuyến đi |
| 2 | Bảng dữ liệu chuyến đi (chuyen_di -> stg_chuyen_di) | Có (gộp sự kiện thành 1 dòng/chuyến, lọc trạng thái hoan_thanh) | Steward dữ liệu chuyến đi, Trưởng khối Tài chính, Trưởng khối Vận hành |
| 3 | Bảng thanh toán (thanh_toan -> stg_thanh_toan) | Có (ghi số tiền thu thật, hoàn tiền và đơn vị tiền tệ từ đối tác) | Trưởng Data Engineering, Steward dữ liệu doanh thu, Trưởng khối Tài chính |
| 4 | Bảng doanh thu theo kênh (doanh_thu_theo_kenh) | Có - điểm biến đổi trọng yếu (ghép chuyến đi với thanh toán, quy đổi đơn vị tiền, cộng gộp theo ngày và kênh) | Trưởng khối Tài chính (Owner), Trưởng nhóm Phân tích kinh doanh, Steward dữ liệu doanh thu, Trưởng Marketing, Trưởng Data Engineering |
| 5 | Dashboard doanh thu (dashboard_doanh_thu -> phan_bo_ngan_sach) | Có (tính tỷ lệ thay đổi theo tuần và tỷ trọng phân bổ ngân sách Marketing) | Trưởng Marketing, Ban Điều hành, Trưởng khối Tài chính |
