# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** NhungAnhChang3ChanPlus
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | @double-n-021, @Hung-341 |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | @Jay-Gabriel, @thbao4545 |
| Quan sát viên: giữ nhịp, kiểm soát 3 lỗi cấm, chấm phiếu | @AnK17-UIT |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - 
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - 
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - 
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - 

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Đã kiểm `capstone/thuat-ngu.md` trên `main`: cả "Chuyến hoàn thành" và "Doanh thu theo kênh" (cùng "Chuyến đã thanh toán ròng") đều đủ sự kiện, khoảng thời gian, hệ thống nguồn và phần không tính. |
| Người duyệt đúng tầng | 20 | Đã ghi một chức danh cụ thể ở đúng tầng liên khối ("Chủ tịch Hội đồng dữ liệu"), không ghi "hội đồng" hay tên phòng ban. |
| Catalog có owner nghiệp vụ | 20 | Đã kiểm PR #2 (`capstone/catalog/README.md`): đủ 11/11 dòng, toàn bộ owner là chức danh nghiệp vụ, tách đúng owner/steward/custodian, cột PII ghi Có/Không, có CDE (chờ merge PR #2 vào `main`). |
| Lineage và lỗi | 10 | PR #2 có đủ 7 cạnh thật (gồm bước ngoài SQL `su_kien_ung_dung -> chuyen_di`) và phân tích tác động; PR #1 chỉ rõ lỗi đơn vị `nghin_VND` của `HK02` (`doi_tac`) vs dao động thật (`doanh_nghiep`). Chưa chấm 20 vì PR #1 chưa chép Câu 3 vào `ngay-03/lab-catalog.md` và chờ Vị trí 1 bổ sung Câu 1, 2, 4 + mục `Kết quả của mảng kỹ thuật` trong `lineage-doanh-thu-theo-kenh.md`. |
| Hợp đồng kiểm tra được | 20 | Đã kiểm `capstone/catalog/hop-dong-chuyen-di.md` trên `main`: có đơn vị VNĐ, 5 ngưỡng chất lượng định lượng bằng số, báo trước 14 ngày và đủ 4 bên dùng. |
| Tổng | 90/100 | Quan sát viên `@AnK17-UIT` chấm theo `RUBRIC.md`; rà lại tiêu chí "Lineage và lỗi" lên 20 sau khi gom đủ PR #1, PR #2 và phần Kỹ thuật 1. |
