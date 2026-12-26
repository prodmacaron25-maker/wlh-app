# WLH

Điều khiển quạt, ổ cắm và xem camera trong nhà qua Wi-Fi, từ điện thoại Android và Android TV.

### [⬇️ Tải bản mới nhất](https://github.com/prodmacaron25-maker/wlh-app/releases/latest)

## Tính năng

| | |
|---|---|
| 🌀 Quạt | Bật/tắt, đổi chế độ, xoay, đèn, hẹn giờ |
| 🔌 Ổ cắm | 2 kênh riêng, hẹn giờ, đặt tên từng ổ |
| 📷 Camera | Xem RTSP (như Tapo), toàn màn hình |
| 📱 Widget | Bật/tắt nhanh ngoài màn hình chính |
| 📺 TV | Gửi danh sách thiết bị từ điện thoại sang |
| 🔄 Cập nhật | App tự báo khi có bản mới |

## Cài đặt

1. Tải `wlh.apk` (điện thoại, Android 7.0 trở lên) hoặc `wlh-tv.apk` (Android TV).
2. Mở file và cho phép cài ứng dụng từ nguồn này.
3. Thêm thiết bị trong app bằng địa chỉ IP của mạch.

## Phần cứng

Muốn điều khiển quạt và ổ cắm thì cần mạch chạy firmware WLH, có trong `wlh-firmware.zip`:

- Quạt Senko: ESP8266 hoặc ESP32-CAM
- Ổ cắm relay 2 kênh: ESP32

Đọc `HUONG-DAN.txt` trong file zip trước khi nạp.

> ⚠️ Mạch relay dùng điện lưới, ngắt điện trước khi đấu dây. Thiết bị không có mật khẩu điều khiển, đừng mở ra internet.
> > **⚠️ Lưu ý cho người dùng WLH TV 2.1 và 2.2**
> Hai bản này chưa có tự cập nhật. Vui lòng tải `wlh-tv.apk` mới nhất
> ở mục [Releases](https://github.com/prodmacaron25-maker/wlh-app/releases/latest)
> và cài đè một lần (không cần gỡ app cũ, dữ liệu được giữ nguyên).
> Từ bản 2.3, app TV tự cập nhật được.
>
> **Note for WLH TV 2.1 / 2.2 users:** these versions cannot self-update.
> Please install the latest `wlh-tv.apk` manually once. No need to uninstall.
