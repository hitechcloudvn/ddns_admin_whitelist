<p align="center"><img src="images/banner-vi.png" alt="DDNS Admin Whitelist"></p>

# Showcase: DDNS Admin Whitelist

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Addon WHMCS cập nhật danh sách IP được đăng nhập quản trị theo IP động của bạn.

Tải về: [PowerPoint](ddns_admin_whitelist-vi.pptx) · [PDF](ddns_admin_whitelist-vi.pdf)

## IP thay đổi, danh sách thì cố định

| Trước đây | Với dự án này |
| --- | --- |
| Đổi địa chỉ là nhân viên không vào được quản trị | Mục cho phép đi theo hostname DDNS |
| Script ghi đè cả danh sách | Chỉ sửa mục có đánh dấu của module |
| DNS lỗi làm danh sách trống | Giữ nguyên địa chỉ gần nhất |

## Addon lo những việc gì

<img src="images/features-vi.png" alt="Tra hostname; Mục có đánh dấu; Không trùng lặp; Gỡ chặn; Chạy theo lịch; Nhật ký">

## Một lần kiểm tra

<img src="images/flow-vi.png" alt="Cron → Tra cứu → So sánh → Cập nhật">

## Các tệp

| Thành phần | Nhiệm vụ |
| --- | --- |
| ddns_admin_whitelist.php | Addon: cấu hình, màn hình và phần cập nhật |
| hooks.php | Chạy kiểm tra sau cron của WHMCS |
| lang/ | Giao diện tiếng Anh và tiếng Việt |
| docs/en, docs/vi | Hướng dẫn cài đặt và sử dụng |

## Thiết lập

1. Chép module vào modules/addons/ rồi kích hoạt
2. Thêm hostname và bấm Add & Check Now
3. Xem địa chỉ đã có trong danh sách của WHMCS chưa
4. Theo dõi nhật ký sau lần cron kế tiếp

```bash
# unpack a release into the WHMCS root
cp -r ddns_admin_whitelist <whmcs>/modules/addons/

# WHMCS Admin, System, Addon Modules: activate it
# add home.example.net, then click Add & Check Now

# the WHMCS cron does the rest
*/5 * * * * php -q <whmcs>/crons/cron.php
```

## Giới hạn

- **Chỉ IPv4.** Bản ghi AAAA không được dùng
- **Không tức thì.** Địa chỉ mới có hiệu lực sau lần kiểm tra kế tiếp, tối đa 30 phút
- **Phụ thuộc vào DNS.** Ai điều khiển hostname thì thêm được địa chỉ vào danh sách
- **Không phải mã nguồn mở.** Chỉ dùng nội bộ, phi thương mại nếu chưa có giấy phép riêng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](ddns_admin_whitelist-vi.pdf)
