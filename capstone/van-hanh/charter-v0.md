# Charter quản trị dữ liệu CaseCo · v0 · Nhóm NhungAnhChang3ChanPlus

> Charter này lớn dần qua 13 ngày. Ngày 3 chỉ bắt buộc mục "Glossary & catalog". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch Hội đồng dữ liệu
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 bộ dữ liệu (100%: owner 11/11, mô tả đã duyệt 11/11, dữ liệu cá nhân 11/11), ngày đo 2026-12-02 bằng lệnh `py -m labkit`
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Đến ngày 2027-03-02, duy trì độ phủ "đủ cả ba" đạt 100% cho toàn bộ bộ dữ liệu sản xuất xuất hiện trên báo cáo điều hành/tài chính và chuẩn hóa tối thiểu 25 thuật ngữ dùng chung trong `capstone/thuat-ngu.md`; chỉ số chất lượng đi kèm là >= 95% thuật ngữ và cột CDE kiểm tra định kỳ khớp 100% với logic SQL thực thi thực tế và 0 thay đổi cấu trúc/đơn vị tiền không có thông báo trước 14 ngày.
- Quy tắc mô tả do AI viết: Mọi mô tả cột hoặc bảng do AI đề xuất bắt buộc mở đầu bằng `[AI, chưa duyệt]` và chưa được tính vào chỉ số độ phủ; chỉ `Steward` miền dữ liệu sau khi đối chiếu với dữ liệu thực tế và SQL nguồn mới được sửa, chịu trách nhiệm và gỡ tiền tố. Tuyệt đối không đưa dữ liệu cá nhân thật (`ho_ten`, `sdt`, `tai_khoan_nhan_tien`) vào prompt và không để AI tự chọn `Owner`, `Steward`, cột dữ liệu cá nhân hay `CDE`.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): `Steward` đề xuất thuật ngữ mới hoặc chỉnh sửa ở trạng thái `Draft` -> `Steward` và `Owner` các khối sử dụng phản biện ở `In Review` -> `Người duyệt` đúng tầng ký (`Trưởng khối` với thuật ngữ nội khối; `Chủ tịch Hội đồng dữ liệu` với thuật ngữ dùng chung từ 2 khối trở lên) chuyển sang `Approved / Published`; phiên bản cũ chuyển `Deprecated` và giữ ghi chú để đối chiếu số liệu lịch sử.
- Nhịp rà lại catalog và glossary: Rà hằng tuần khi `scripts/lineage.py` cảnh báo có bộ dữ liệu mới ngoài catalog hoặc phát sinh bản ghi trùng `-B`; rà tổng thể định kỳ mỗi quý; rà đột xuất trong `<= 24 giờ` khi phát hiện thay đổi schema/đơn vị hoặc chỉ số báo cáo biến động bất thường `>= 5%`.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Có thể bị làm đẹp bằng cách dùng AI sinh hàng loạt mô tả trôi chảy nhưng sai ngữ nghĩa (như ghi `so_tien` luôn là `VND` dù có dòng `nghin_VND`), hoặc gán đại `Data Engineering` / tên phòng ban làm Owner để đẩy tỷ lệ phủ lên 100%. Nhóm chặn bằng 3 cơ chế: (1) `labkit` không tính mô tả có `[AI, chưa duyệt]` và chặn mọi Owner thuộc `DE`/`IT`/phòng ban/tập thể; (2) tách riêng độ phủ và chỉ số chất lượng đối chiếu mẫu 10% bảng trọng yếu mỗi tháng với SQL/dữ liệu gốc; (3) yêu cầu mọi mô tả được duyệt phải có chữ ký `Steward` gắn trách nhiệm kiểm tra cột `don_vi` và miền giá trị thực tế.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
