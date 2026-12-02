# Charter quản trị dữ liệu CaseCo · v0 · Nhóm NhungAnhChang3ChanPlus

> Charter này lớn dần qua 13 ngày. Ngày 3 chỉ bắt buộc mục "Glossary & catalog". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Trưởng Văn phòng Governance (Chủ tịch Hội đồng dữ liệu) chịu trách nhiệm chung về khung vận hành catalog; từng bộ dữ liệu trong catalog do một chức danh nghiệp vụ cụ thể làm owner (không giao cho Data Engineering hay IT).
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): `11/11` bộ dữ liệu (`100%`: owner `11/11`, mô tả đã duyệt `11/11`, dữ liệu cá nhân `11/11`), đo ngày `2026-12-02` bằng `python3 -m labkit` trên 11 bộ dữ liệu lõi của pipeline doanh thu và dữ liệu tài xế CaseCo.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Trước ngày `2027-03-02`, đạt độ phủ "đủ cả ba" `>= 90%` cho toàn bộ các bảng Tier-1 phục vụ báo cáo tài chính, vận hành và marketing; kèm chỉ số chất lượng: `>= 95%` bảng qua kiểm tra chọn mẫu hằng tháng khớp đúng schema và đơn vị tiền tệ thực tế, `0` mô tả `[AI, chưa duyệt]` tồn quá 14 ngày và `100%` bộ dữ liệu xuất hiện trong lineage tự động phải có dòng trong catalog.
- Quy tắc mô tả do AI viết: Mọi mô tả bảng/cột hoặc thuật ngữ do AI gợi ý khi chưa có người rà soát phải bắt đầu bằng tiền tố `[AI, chưa duyệt]` và không được tính vào "mô tả đã duyệt" khi đo độ phủ. Steward phải đối chiếu lại SQL và dữ liệu thực tế trước khi bỏ tiền tố (khi bỏ tiền tố, Steward chịu trách nhiệm như tự viết). AI không được tự chọn owner, steward, cột dữ liệu cá nhân hay CDE; không đưa giá trị dữ liệu cá nhân thật vào prompt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Steward hoặc đại diện khối nghiệp vụ đề xuất (`Nháp`) -> Steward miền kiểm tra đủ 3 thành phần (sự kiện, khoảng thời gian, hệ thống nguồn), phần loại trừ và đối chiếu với SQL (`Chờ duyệt`) -> Người duyệt đúng tầng ký ban hành: `Owner của mảng` nếu thuật ngữ chỉ dùng nội bộ 1 khối, hoặc `Chủ tịch Hội đồng dữ liệu` nếu dùng chung nhiều khối (không ghi chung chung là "Hội đồng") -> chuyển trạng thái `Đã duyệt` kèm số phiên bản và ngày hiệu lực.
- Nhịp rà lại catalog và glossary: Steward rà soát hằng tháng và ngay khi có thay đổi schema/pipeline (hoặc khi `python3 scripts/lineage.py --ghi` cảnh báo bộ dữ liệu mới chưa có trong catalog); Chủ tịch Hội đồng dữ liệu cùng các Owner nghiệp vụ rà soát và ký xác nhận toàn diện hằng quý.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Có thể bị làm đẹp bằng cách dùng AI sinh mô tả hàng loạt rồi gỡ `[AI, chưa duyệt]` mà không kiểm chứng thực tế, viết mô tả sáo rỗng, gán đại owner cho đội kỹ thuật, hoặc loại bớt bảng đang thiếu khỏi catalog để giữ tỷ lệ `100%`. Nhóm chặn bằng 4 lớp: (1) chỉ đếm mô tả đã bỏ tag `[AI, chưa duyệt]`; (2) đối chiếu tự động giữa `lineage.py` và catalog để phát hiện bảng bị bỏ sót; (3) kiểm tra chọn mẫu ngẫu nhiên hằng tháng đối chiếu mô tả với SQL/dữ liệu thật (như kiểm tra cột `don_vi` chứa `nghin_VND` trong `thanh_toan`); (4) Owner nghiệp vụ ký xác nhận định kỳ hằng quý.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
