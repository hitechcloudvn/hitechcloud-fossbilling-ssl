<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="HiTechCloud Chứng chỉ SSL cho FOSSBilling: Loại sản phẩm FOSSBilling giao Chứng chỉ SSL của HiTechCloud khi kích hoạt đơn"></p>

# HiTechCloud Chứng chỉ SSL cho FOSSBilling

[English](README.md) · **Tiếng Việt**

Module FOSSBilling `Servicehitechcloudssl` thêm loại sản phẩm để bán chứng chỉ SSL Sectigo và các hãng khác của HiTechCloud. Khách đặt mua và trả tiền trên FOSSBilling; module đặt dịch vụ trên tài khoản [my.hitechcloud.vn](https://my.hitechcloud.vn) của bạn qua User API công khai và trả bằng số dư. Mã dùng chung của [hitechcloud-fossbilling-core](https://github.com/hitechcloudvn/hitechcloud-fossbilling-core) đi kèm trong zip phát hành.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-fossbilling-ssl-vi.pptx), [PDF](docs/presentation/hitechcloud-fossbilling-ssl-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module FOSSBilling làm được gì: Đặt đơn khi kích hoạt; Chi tiết chứng chỉ; Gia hạn; Nhập sản phẩm; Tạm ngưng minh bạch; Huỷ và xoá"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Kích hoạt đơn → Gửi đơn → Trả bằng số dư → Đã đặt chứng chỉ"></p>

## Yêu cầu

FOSSBilling 0.8.x, PHP 8.3+, tài khoản my.hitechcloud.vn có token cá nhân (`hbuat_…`) và đủ số dư.

## Cài đặt

1. Tải `hitechcloud-fossbilling-ssl-vX.Y.Z.zip` ở [Releases](https://github.com/hitechcloudvn/hitechcloud-fossbilling-ssl/releases), giải nén vào thư mục `modules/` của FOSSBilling (được `modules/Servicehitechcloudssl/`, đã kèm thư viện).
2. Admin → Extensions → kích hoạt **HiTechCloud SSL Certificates**.
3. Mở phần cài đặt: môi trường (nên bắt đầu bằng **OTE sandbox**), token, *trả hoá đơn gốc bằng số dư*, hệ số markup.
4. Bấm **Test connection**, rồi **Import products** (sản phẩm tạo ở trạng thái tắt để bạn soát tên và giá).
5. Từng sản phẩm, tab *Configuration*: mã sản phẩm HiTechCloud (import đã điền), chế độ tạm ngưng, chế độ huỷ, JSON tuỳ chọn cấu hình (ví dụ hệ điều hành `{"3656": {"21223": 1}}`, lấy mã ở `GET /order/{product_id}`).

## Ánh xạ chức năng

| FOSSBilling | HiTechCloud User API |
|---|---|
| Kích hoạt đơn (`create` + `activate`) | `POST /order/{product_id}` với chu kỳ, hostname/tên miền và tuỳ chọn cấu hình, rồi `POST /invoice/{id}/credit`. Mã dịch vụ gốc được lưu; thử lại chỉ thanh toán lại hoá đơn đang mở, không đặt đơn lần hai. |
| Gia hạn (`renew`) | `POST /service/{id}/renew` + trả bằng số dư; chưa trả được → gia hạn báo lỗi kèm lý do |
| Tạm ngưng / mở lại | User API không hỗ trợ: module **báo lỗi**, trừ khi sản phẩm đặt chế độ tạm ngưng "chỉ cục bộ" (dịch vụ gốc vẫn chạy và vẫn tính tiền). |
| Huỷ | `POST /service/{id}/cancel` cuối kỳ (mặc định) hoặc ngay (theo cấu hình sản phẩm) |
| Bỏ huỷ | User API không có → báo lỗi kèm giải thích |
| Xoá đơn | Chấm dứt dịch vụ gốc (`immediate=true`) nếu chưa huỷ, rồi xoá bản ghi cục bộ |
| Đổi gói | Admin API `admin/servicehitechcloudssl/change_package` → `POST /service/{id}/upgrade` (FOSSBilling không có hook nâng cấp) |
| Trang khách | Chi tiết dịch vụ |
| Kiểm tra kết nối | `GET /details` |
| Nhập sản phẩm | `admin/servicehitechcloudssl/import`: sản phẩm của nhóm, giá đã cộng markup (1M/3M/6M/1Y/2Y/3Y) |

## Giới hạn

- Tạm ngưng, bỏ huỷ và đổi gói phụ thuộc User API; thao tác không hỗ trợ sẽ **báo lỗi rõ ràng**, không giả thành công.
- Dịch vụ gốc tính tiền vào tài khoản HiTechCloud của bạn từ lúc tạo, không phụ thuộc khách đã trả bạn hay chưa.
- Trên OTE, thao tác ghi được mô phỏng và vài endpoint (bật/tắt VM, tuỳ chọn nâng cấp) trả `501 ote_not_simulated`.

## Đã kiểm thử

Module này **chưa** được cài vào FOSSBilling để thử với OTE; nó sinh từ cùng lõi với module Cloud Server (đã thử đầu-cuối). Các lời gọi lõi mà module dùng đã chạy trên OTE (27/12/2026, tài khoản sandbox): đặt mua sản phẩm 1698 + trả bằng số dư, xem chi tiết, gia hạn + trả bằng số dư, tạm ngưng bị từ chối đúng thông báo, huỷ cuối kỳ.

CI chạy bộ kiểm thử vòng đời dùng chung của lõi trên module này với HTTP giả lập (không gọi mạng).

## Giấy phép

MIT

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)
