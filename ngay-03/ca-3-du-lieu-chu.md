# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** NhungAnhChang3ChanPlus
**Vai trong ca này:** dẫn `@Hung-341` · ghi `@AnK17-UIT` · trình bày `@thbao4545` · phản biện `@double-n-021`, `@Jay-Gabriel`

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Chặn **lúc nhà cung cấp gửi và lúc nhập vào SAP** bằng quy tắc bắt buộc đơn vị chuẩn `cm` (không cho chọn `inch`) và kiểm tra miền giá trị bất thường theo nhóm hàng. |
| Sai thứ tự dài · rộng · cao | Chặn **lúc nhập liệu trên biểu mẫu/SAP** bằng nhãn rõ từng chiều kèm quy tắc kiểm tra chéo (ví dụ thể tích thùng và tỷ lệ kích thước hợp lệ với chuẩn kệ/pallet). |
| Sai đơn vị tiền | Chặn **lúc nhận dữ liệu từ nhà cung cấp và lúc nhập** bằng danh mục tiền tệ hợp lệ (`CAD` cố định theo thị trường Canada) và cảnh báo khi giá vốn lệch quá ngưỡng so với giá tham chiếu. |
| Dữ liệu giả để "cho qua" | Chặn **trước khi kích hoạt bản ghi trên SAP** bằng quy tắc từ chối giá trị giữ chỗ (`TBD`, `0`, `999999`, `test`), tách môi trường cài đặt khỏi dữ liệu sản xuất và chỉ cho đặt hàng mã đã qua duyệt. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- "Nguồn sự thật" (golden record / system of record) là bản ghi chuẩn duy nhất, đã được kiểm chứng và chỉ định rõ hệ thống ưu tiên cho từng trường của một thực thể (sản phẩm hay tài xế), để mọi bộ phận dùng chung thay vì mỗi nơi giữ một bản lệch nhau.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | `tai_xe_ho_so` (Nhóm Quản lý tài xế) | Đã đối chiếu trực tiếp với giấy tờ tùy thân (CCCD/GPLX), giữ đúng dấu tiếng Việt ("Nguyễn Văn An"). |
| Biển số | `tai_xe_ho_so` (Nhóm Quản lý tài xế) | Đã xác minh theo giấy đăng ký xe và được cập nhật mới hơn (9/2026) so với lúc tài xế tự đăng ký (3/2025). |
| Số điện thoại | `tai_xe_thanh_toan` (Hệ thống thanh toán) hoặc `tai_xe_ung_dung` sau xác thực OTP | Hệ thống thanh toán có mốc cập nhật gần nhất (11/2026) gắn với xác thực giao dịch/ngân hàng; cần đồng bộ lại về hồ sơ nếu tài xế đổi số liên hệ. |
| Tài khoản nhận tiền | `tai_xe_thanh_toan` (Hệ thống thanh toán) | Là hệ thống duy nhất lưu trữ và đối soát trực tiếp thông tin ngân hàng, tài khoản chi trả cho tài xế. |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. **Đơn vị đo và tiền tệ thống nhất:** 100% trường kích thước dùng đơn vị `cm`, giá cước/giá vốn dùng đơn vị `VNĐ` (hoặc `CAD` tại Target Canada), 0% bản ghi lẫn đơn vị khác.
2. **Định danh duy nhất, không rỗng:** 100% mã định danh (`chuyen_id` / mã sản phẩm UPC) là duy nhất (0% trùng lặp, 0% `NULL`).
3. **Đầy đủ dữ liệu trọng yếu:** >= 99,5% bản ghi hoàn thành có đủ trường giá (`gia_cuoc_vnd`) không `NULL` và >= 99,9% nằm trong miền giá hợp lệ (10.000–5.000.000 VNĐ đối với `chuyen_di`).
4. **Độ tươi và thời hạn sẵn sàng dữ liệu:** 100% dữ liệu ngày `T` được nạp đầy đủ trước `01:00` ngày `T+1` (độ trễ <= 60 phút).
5. **Cam kết báo trước khi thay đổi cấu trúc/đơn vị:** Bên tạo dữ liệu phải thông báo bằng văn bản qua kênh chính thức ít nhất **14 ngày** trước khi thay đổi schema, định nghĩa hoặc đơn vị tiền tệ.
