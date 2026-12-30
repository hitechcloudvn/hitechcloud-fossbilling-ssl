<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Chứng chỉ SSL cho FOSSBilling"></p>

# Showcase: HiTechCloud Chứng chỉ SSL cho FOSSBilling

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Loại sản phẩm FOSSBilling giao Chứng chỉ SSL của HiTechCloud khi kích hoạt đơn.

Tải về: [PowerPoint](hitechcloud-fossbilling-ssl-vi.pptx) · [PDF](hitechcloud-fossbilling-ssl-vi.pdf)

## Bán, gia hạn, tính tiền chứng chỉ ở một nơi

| Trước đây | Với dự án này |
| --- | --- |
| Chứng chỉ đặt bằng tay, đến hạn lại dễ quên gia hạn | Bước kích hoạt tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại chỉ trả hoá đơn còn mở, không đặt lần hai |
| Khách phải hỏi hỗ trợ xem chứng chỉ đã cấp chưa | Trang khách hiện dữ liệu dịch vụ lấy trực tiếp từ User API |

## Module FOSSBilling làm được gì

<img src="images/features-vi.png" alt="Đặt đơn khi kích hoạt; Chi tiết chứng chỉ; Gia hạn; Nhập sản phẩm; Tạm ngưng minh bạch; Huỷ và xoá">

## Từ hoá đơn đã trả đến đơn chứng chỉ

<img src="images/flow-vi.png" alt="Kích hoạt đơn → Gửi đơn → Trả bằng số dư → Đã đặt chứng chỉ">

## Bên trong module FOSSBilling

| Thành phần | Nhiệm vụ |
| --- | --- |
| Service.php | Lớp loại sản phẩm, dựa trên BaseService của lõi |
| Api/Admin.php | Kiểm tra kết nối, nhập sản phẩm, thông tin, thao tác, đổi gói |
| Api/Client.php | Thông tin và thao tác; khách chỉ truy cập được đơn của mình |
| templates/ | Trang Twig cho cài đặt, cấu hình sản phẩm, trang quản trị và trang khách |
| manifest.json | Tên, phiên bản và yêu cầu của extension |

## Cài lên FOSSBilling

1. Giải nén zip phát hành vào modules/
2. Kích hoạt HiTechCloud SSL Certificates trong Extensions
3. Đặt OTE sandbox, token, markup rồi bấm Test connection
4. Nhập sản phẩm, soát lại rồi bật những gì bạn bán

```bash
cd /path/to/fossbilling
unzip hitechcloud-fossbilling-ssl-vX.Y.Z.zip \
  -d modules/

# Admin > Extensions > activate
#   HiTechCloud SSL Certificates
# module settings: OTE sandbox, token, markup
# Test connection, then Import products
```

## Cần kiểm tra trước khi bán

- **Chưa cài thử vào FOSSBilling.** Lời gọi API đã chạy trên OTE. Module Cloud Server sinh từ cùng lõi đã thử trên FOSSBilling 0.8.9
- **Yêu cầu.** FOSSBilling 0.8.x, PHP 8.3+, tài khoản HiTechCloud có token cá nhân và đủ số dư
- **Đổi gói qua API.** FOSSBilling không có hook nâng cấp: gọi phương thức change_package trong admin API của module
- **Cấp chứng chỉ ở cổng khách.** CSR và xác thực tên miền làm ở my.hitechcloud.vn sau khi đặt đơn

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-fossbilling-ssl-vi.pdf)
