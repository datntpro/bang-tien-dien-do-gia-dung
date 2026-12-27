# Bảng tiền điện đồ gia dụng (Việt Nam)

Điện năng tiêu thụ và tiền điện mỗi tháng của 46 trường hợp dùng đồ gia dụng: máy sưởi, điều hòa, máy sấy, máy hút ẩm, bình nóng lạnh, bếp từ, nồi cơm và các món khác. Tiền tính theo biểu giá điện sinh hoạt 5 bậc áp dụng từ 01/11/2026, **chưa gồm thuế GTGT (VAT)**.

Dữ liệu do Nhà Sành Điệu tổng hợp, ngày kiểm: 16/12/2026. Không có số nào do Nhà Sành Điệu tự đo.

## English summary

Estimated electricity use and monthly cost of 46 household appliance scenarios in Vietnam: heaters, air conditioners, dryers, dehumidifiers, water heaters, induction cookers and more. Costs are in Vietnamese dong (VND), use the five-tier residential tariff effective 1 November 2026, and exclude VAT. Most rows are upper bounds based on rated power. The rest are estimated scenarios, third-party medians or standard limits; see the `co_so` column. Nothing here was measured by the publisher. Text values are in Vietnamese. License: CC BY 4.0.

## File

`bang-tien-dien-do-gia-dung.csv`: 46 dòng, 13 cột, mã hóa UTF-8 có BOM, phân cách bằng dấu phẩy, dấu thập phân là dấu chấm. Ô trống nghĩa là không áp dụng hoặc nguồn không nêu.

| Cột | Đơn vị | Nghĩa (English) |
|---|---|---|
| `thiet_bi` | chữ | Thiết bị và cách dùng (appliance and usage scenario) |
| `mau` | chữ | Mẫu máy; trống nếu số không thuộc một mẫu cụ thể (model) |
| `cong_suat_w` | W | Công suất (power) |
| `kwh_moi_lan` | kWh | Điện năng cho một lần dùng (energy per use) |
| `don_vi_lan` | chữ | "Một lần" là gì: đêm, tối, ngày, mẻ, lần đun, lần tắm, lần (unit of one use) |
| `so_lan_thang` | lần/tháng | Số lần dùng mỗi tháng, là giả định (assumed uses per month) |
| `kwh_thang` | kWh/tháng | Điện năng mỗi tháng (energy per month) |
| `tien_thang_bac1` | đồng/tháng | Tiền nếu toàn bộ số kWh tính ở giá bậc 1, chưa VAT (monthly cost at tier 1) |
| `tien_thang_bac3` | đồng/tháng | Như trên, ở giá bậc 3 (at tier 3) |
| `tien_thang_bac5` | đồng/tháng | Như trên, ở giá bậc 5 (at tier 5) |
| `co_so` | chữ | Cơ sở của số liệu, xem mục dưới (basis of the figure) |
| `url_bai` | URL | Bài giải thích giả định và dẫn nguồn của dòng đó (source article) |
| `ngay_kiem` | YYYY-MM-DD | Ngày kiểm số liệu (date checked) |

## Cách tính

- `kwh_thang` = `kwh_moi_lan` × `so_lan_thang`
- `tien_thang_bacN` = `kwh_thang` × giá bậc N, làm tròn đến trăm đồng

Ba cột tiền giả định toàn bộ số điện của thiết bị rơi vào một bậc. Thực tế thiết bị rơi vào bậc nào tùy lượng điện cả nhà đang dùng.

## Số nào là danh định, số nào là ước tính

Xem cột `co_so`:

| Giá trị | Số dòng | Hiểu thế nào |
|---|---|---|
| Công suất danh định (mức trần) | 32 | Tính từ công suất hãng hoặc người bán công bố, chạy liền suốt thời gian ghi ở cột `thiet_bi`. Máy có máy nén hoặc bộ ngắt nhiệt thường dùng ít hơn. |
| Kịch bản ước tính của bài | 9 | Có thêm giả định, ví dụ rơ-le đóng 50% thời gian. Không phải số đo. |
| Trung vị theo loại máy (nguồn ngoài) | 3 | Số trung vị của một loại máy do bên khác tổng hợp, không phải của một mẫu cụ thể. |
| Mức trần tiêu chuẩn | 2 | Giới hạn trong một tiêu chuẩn, không phải số của một mẫu cụ thể. |

Số giờ và số lần dùng ở mọi dòng đều là giả định.

## Biểu giá điện

Quyết định số 2892/QĐ-BCT ngày 31/10/2026 của Bộ Công Thương, áp dụng từ 01/11/2026 ([EVN đăng bản ký](https://evn.com.vn/d/vi-VN/news/Quyet-dinh-so-2892QD-BCT-ngay-31102026-cua-Bo-Cong-Thuong-quy-dinh-ve-gia-ban-dien-60-3566-510199)). Đồng/kWh, chưa VAT:

| Bậc | kWh trong tháng | Giá |
|---|---|---|
| 1 | 0 - 100 | 1.901 |
| 2 | 101 - 200 | 2.289 |
| 3 | 201 - 400 | 2.894 |
| 4 | 401 - 700 | 3.456 |
| 5 | Từ 701 | 3.844 |

Muốn tính theo số giờ và số điện của nhà bạn, kèm VAT, dùng [máy tính tiền điện](https://nhasanhdieu.com/may-tinh-tien-dien/).

## Giấy phép và cách ghi nguồn

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): được sao chép, sửa và dùng lại, kể cả cho mục đích thương mại, miễn là ghi nguồn. Mẫu ghi nguồn:

> [Bảng tiền điện đồ gia dụng](https://nhasanhdieu.com/bang-tien-dien-do-gia-dung/), Nhà Sành Điệu, cập nhật 16/12/2026. Giấy phép CC BY 4.0.

## Minh bạch

Nhà Sành Điệu là trang so sánh đồ gia dụng, có dùng link tiếp thị liên kết và có thể nhận hoa hồng khi người đọc mua hàng qua link trên trang. Bộ dữ liệu này không chứa link tiếp thị liên kết.

## Cập nhật

- 27/12/2026: đăng lần đầu, số liệu kiểm ngày 16/12/2026.
