# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** NhungAnhChang3ChanPlus
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | @double-n-021, @Hung-341 |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | @thbao4545, @Jay-Gabriel |
| Quan sát viên: giữ nhịp, kiểm soát 3 lỗi cấm, chấm phiếu | @AnK17-UIT |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có 2 kênh có một tuần giảm khoảng 18% (theo kết quả `py scripts/chay_pipeline.py` và `du-lieu/ket-qua/dashboard_doanh_thu.csv`): kênh `doanh_nghiep` giảm −18,4% ở tuần `2026-11-16` (`30.393.000 -> 24.801.000` đồng) và kênh `doi_tac` giảm −18,9% ở tuần `2026-11-23` (`42.556.000 -> 34.519.025` đồng).
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Theo `py scripts/lineage.py --tac-dong thanh_toan`, 4 bảng phía sau bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - Lỗi dữ liệu (`doi_tac`, tuần `2026-11-23`): doanh thu hiển thị giảm −18,9% (`42.556.000 -> 34.519.025` đồng) dù số chuyến tăng `280 -> 294`. Trong `du-lieu/raw/thanh_toan.csv` có 67 khoản của đối tác `HK02` ghi `don_vi = 'nghin_VND'`, tổng `so_tien = 9.025` nghìn đồng (ví dụ `TT003786`, `CD004201`, `HK02`, `102 nghin_VND`). File `du-lieu/sql/03_doanh_thu_theo_kenh.sql` cộng thẳng `SUM(t.so_tien)` mà không quy đổi theo `t.don_vi`; nếu nhân `1.000` cho 67 khoản `nghin_VND` thì doanh thu thực tế là `43.535.000` đồng (`+2,3%`).
   - Dao động thật (`doanh_nghiep`, tuần `2026-11-16`): doanh thu giảm −18,4% (`30.393.000 -> 24.801.000` đồng), cùng chiều với số chuyến giảm `205 -> 172` (−16,1%); 100% khoản thanh toán thành công của kênh này trong cả hai tuần đều dùng `don_vi = 'VND'`, không bị trộn đơn vị.
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Trên kỳ `2/11–29/11/2026` (`du-lieu/sql/phan-tich/dinh-nghia-{a,b,c}.sql`): Định nghĩa A (Vận hành — tài xế bấm kết thúc chuyến trên `chuyen_di`) = `5.083`; Định nghĩa B (Tài chính — thanh toán thành công trừ hoàn tiền trong 7 ngày trên `thanh_toan`) = `4.894`; Định nghĩa C (Marketing — lượt đặt không bị hủy trong 2 phút đầu trên `su_kien_ung_dung`) = `5.247`.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Đã kiểm `capstone/thuat-ngu.md` trên `main`: cả "Chuyến hoàn thành" và "Doanh thu theo kênh" (cùng "Chuyến đã thanh toán ròng") đều đủ sự kiện, khoảng thời gian, hệ thống nguồn và phần không tính. |
| Người duyệt đúng tầng | 20 | Đã ghi một chức danh cụ thể ở đúng tầng liên khối ("Chủ tịch Hội đồng dữ liệu"), không ghi "hội đồng" hay tên phòng ban. |
| Catalog có owner nghiệp vụ | 20 | Đã kiểm `capstone/catalog/README.md` đã merge vào `main`: đủ 11/11 dòng, toàn bộ owner là chức danh nghiệp vụ, tách đúng owner/steward/custodian, cột PII ghi Có/Không, đủ CDE. |
| Lineage và lỗi | 20 | Đủ 7 cạnh thật (gồm bước ngoài SQL `su_kien_ung_dung -> chuyen_di`), đã đối chiếu `lineage-tu-dong.md`, có phân tích tác động `thanh_toan`, đủ Câu 1–4 kèm bằng chứng `HK02 nghin_VND` vs `doanh_nghiep` và đã điền mục `Kết quả của mảng kỹ thuật`. |
| Hợp đồng kiểm tra được | 20 | Đã kiểm `capstone/catalog/hop-dong-chuyen-di.md` trên `main`: có đơn vị VNĐ, 5 ngưỡng chất lượng định lượng bằng số, báo trước 14 ngày và đủ 4 bên dùng. |
| Tổng | 100/100 | Quan sát viên `@AnK17-UIT` và nhóm rà soát lại sau khi gom đủ phần Kỹ thuật 1, PR #1 và PR #2 trên `main`. |
