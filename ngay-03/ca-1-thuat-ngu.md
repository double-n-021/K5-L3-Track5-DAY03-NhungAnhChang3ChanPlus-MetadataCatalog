# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** NhungAnhChang3ChanPlus
**Vai trong ca này:** dẫn `@double-n-021` · ghi `@AnK17-UIT` · trình bày `@Hung-341` · phản biện `@Jay-Gabriel`, `@thbao4545`

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Mọi ca tử vong ở người từng có kết quả xét nghiệm COVID-19 dương tính, **không giới hạn khoảng thời gian** sau xét nghiệm, đối chiếu từ hệ thống kết quả xét nghiệm và hồ sơ tử vong. |
| B · 28 ngày | Ca tử vong ở người có kết quả xét nghiệm COVID-19 dương tính xảy ra **trong vòng 28 ngày** kể từ ngày lấy mẫu dương tính đầu tiên, đối chiếu từ hệ thống kết quả xét nghiệm và hồ sơ tử vong. |
| C · 60 ngày | Ca tử vong ở người có kết quả xét nghiệm COVID-19 dương tính xảy ra **trong vòng 60 ngày** kể từ mẫu dương tính đầu tiên (hoặc lâu hơn nếu giấy chứng tử ghi COVID-19), đối chiếu từ hệ thống xét nghiệm, hồ sơ tử vong và giấy chứng tử. |

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Hệ thống của PHE **không ghi sai** bản ghi xét nghiệm hay ca tử vong nào; vấn đề nằm ở **định nghĩa thiếu khoảng thời gian (cửa sổ thời gian)** nên gộp cả người đã khỏi bệnh và tử vong vì nguyên nhân khác (như tai nạn), đồng thời làm số liệu nước Anh lệch với Scotland (chỉ tính 28 ngày).

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- Ở cấp quốc gia (PHE): **Giám đốc Y tế trưởng / Bộ trưởng Y tế** (chức danh nghiệp vụ cấp chiến lược chịu trách nhiệm về ý nghĩa công bố công khai), còn ở CaseCo cho thuật ngữ liên khối là **Chủ tịch Hội đồng dữ liệu**. Không phải đội dữ liệu (Data Engineering/IT) vì đội dữ liệu chỉ là custodian vận hành kỹ thuật, không chịu trách nhiệm nghiệp vụ về ý nghĩa con số dùng ra quyết định.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: Chuyến đặt xe mà tài xế đã bấm kết thúc chuyến (`trang_thai = 'hoan_thanh'`), tính theo mốc thời gian `ket_thuc_luc` (giờ Việt Nam) trong kỳ báo cáo tuần từ Thứ Hai 00:00 đến Chủ nhật 23:59, lấy từ hệ thống Ứng dụng đặt xe (bảng `chuyen_di`, qua `stg_chuyen_di`); không tính chuyến hủy, chuyến chưa kết thúc và chuyến thử nghiệm.
- Con số và lý do: Ba con số khác nhau (5.083 · 4.894 · 5.247) không phải do nhập sai mà do ba khối chọn **sự kiện, mốc thời gian và hệ thống nguồn** khác nhau (Vận hành đếm bấm kết thúc trên `chuyen_di`, Tài chính đếm thanh toán thành công trừ hoàn tiền 7 ngày trên `thanh_toan`, Marketing đếm chuyến không hủy trong 2 phút đầu trên `su_kien_ung_dung`). Định nghĩa chuẩn "Chuyến hoàn thành" của nhóm khớp với con số **5.083** (còn con số **4.894** của Tài chính tách thành thuật ngữ riêng *"Chuyến đã thanh toán ròng"* trong `capstone/thuat-ngu.md`).
