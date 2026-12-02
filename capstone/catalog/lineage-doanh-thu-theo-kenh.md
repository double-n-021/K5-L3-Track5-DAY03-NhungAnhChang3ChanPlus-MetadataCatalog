# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung -->|ứng dụng ghi, ngoài SQL| chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | chuyen_di | Ứng dụng đặt xe gộp các sự kiện của `su_kien_ung_dung` thành một dòng mỗi chuyến, gán `trang_thai` và `ket_thuc_luc`. Bước này chạy trong ứng dụng, không có file SQL | Có: nếu cách gán `trang_thai` hay `ket_thuc_luc` đổi thì số chuyến hoàn thành đổi | Trưởng khối Vận hành; Trưởng khối Tài chính |
| 2 | stg_chuyen_di | `01_stg_chuyen_di.sql`: lọc `trang_thai = 'hoan_thanh'`, bỏ chuyến hủy | Có: điều kiện lọc quyết định chuyến nào được đếm | Trưởng khối Vận hành; Trưởng khối Tài chính |
| 3 | stg_thanh_toan | `02_stg_thanh_toan.sql`: lọc `trang_thai = 'thanh_cong'`; giữ nguyên `so_tien` và `don_vi`, không quy đổi đơn vị, không trừ hoàn tiền | Có: lọc thanh toán và đơn vị của `so_tien` quyết định số tiền đi tiếp | Trưởng khối Tài chính |
| 4 | doanh_thu_theo_kenh | `03_doanh_thu_theo_kenh.sql`: LEFT JOIN chuyến với thanh toán theo `chuyen_id`, nhóm theo ngày `ket_thuc_luc` và `kenh`, đếm chuyến và cộng `so_tien` (chuyến không có thanh toán tính 0) | Có: phép ghép, mốc ngày và phép cộng tiền tạo ra con số doanh thu | Trưởng khối Tài chính; Trưởng nhóm Phân tích kinh doanh; Trưởng Marketing |
| 5 | dashboard_doanh_thu | `04_dashboard_doanh_thu.sql`: cộng theo tuần bắt đầu thứ Hai, tính `thay_doi_pct` so với tuần trước cùng kênh | Có: cách cắt tuần và công thức % thay đổi | Trưởng nhóm Phân tích kinh doanh; Trưởng Marketing |
| 6 | phan_bo_ngan_sach | `05_phan_bo_ngan_sach.sql`: lấy tuần gần nhất, chia doanh thu mỗi kênh cho tổng ba kênh ra `ty_le_ngan_sach_pct` | Có: một tuần doanh thu sai làm lệch ngân sách tuần tới | Trưởng Marketing |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach` (khớp với `python3 scripts/lineage.py --tac-dong thanh_toan`).

Người phải được báo trước: Trưởng khối Tài chính (owner `thanh_toan`, `stg_thanh_toan`, `doanh_thu_theo_kenh`); Trưởng nhóm Phân tích kinh doanh (owner `dashboard_doanh_thu`); Trưởng Marketing (owner `phan_bo_ngan_sach`, dùng để chia ngân sách); Steward dữ liệu doanh thu; Trưởng Data Engineering (custodian, chạy pipeline mỗi đêm).

## Kết quả của mảng kỹ thuật

-

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- Cạnh `su_kien_ung_dung → chuyen_di` có trong bản vẽ tay nhưng công cụ không thấy: `lineage.py` chỉ đọc `du-lieu/sql/0*.sql`, còn bảng `chuyen_di` do ứng dụng đặt xe ghi từ sự kiện, không qua file SQL nào. Đây cũng là bước có thể làm đổi số chuyến hoàn thành, nên lineage nghiệp vụ phải giữ nó.
