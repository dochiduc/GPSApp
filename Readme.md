# GPSApp — Ứng Dụng Theo Dõi Hành Trình GPS (Expo React Native & Đóng Gói APK)

Ứng dụng di động xây dựng bằng **React Native (Expo SDK 58.0.0)** với giao diện tông màu **Đỏ – Đen – Vàng Gold**, hỗ trợ theo dõi tọa độ GPS theo thời gian thực, tính quãng đường di chuyển bằng công thức Haversine, lưu trữ lịch sử hành trình cục bộ trên thiết bị và đóng gói thành tệp cài đặt **`.apk`** cho Android thông qua **EAS Build**.

---

## 1. Thông Tin Dự Án & Liên Kết

* **Tên ứng dụng:** GPSApp (`GPSAppExpo`)
* **Android Package ID:** `com.grondwalker.GPSAppExpo`
* **Tài khoản Expo / EAS:** `@grondwalker` (`https://expo.dev/accounts/grondwalker/projects/GPSAppExpo`)
* **Link Expo Snack:** `https://snack.expo.dev/@grondwalker/gpsapp`
* **Link EAS Build Log:** `https://expo.dev/accounts/grondwalker/projects/GPSAppExpo/builds/2c37fd05-d5c2-4d7b-959a-2f21d899dd7c`
* **Tệp cài đặt Android:** `GPSAppExpo.apk` *(tải từ mục Builds trên trang quản trị Expo sau khi hoàn tất build)*

---

## 2. Chức Năng Chính Của Ứng Dụng

* **Xin & xử lý quyền truy cập vị trí (`expo-location`):** Kiểm tra trạng thái quyền vị trí (`granted`, `denied`, `undetermined`), hiển thị thông báo rõ ràng kèm nút cấp lại quyền hoặc mở nhanh Cài đặt thiết bị khi bị từ chối.
* **Theo dõi tọa độ theo thời gian thực:** Hiển thị Vĩ độ (`Latitude`), Kinh độ (`Longitude`), độ chính xác (`±m`) và thời gian ghi nhận (`HH:MM:SS`).
* **Tính quãng đường bằng công thức Haversine:** Tự động lọc nhiễu tọa độ theo độ chính xác và cộng dồn tổng quãng đường di chuyển (`m` / `km`) theo thời gian thực.
* **Quản lý vòng đời ứng dụng (`AppState`):** Tự động tạm dừng ghi nhận quãng đường khi ứng dụng chuyển sang nền (`background`/`inactive`) và tiếp tục theo dõi khi quay lại trạng thái hoạt động (`active`).
* **Lưu trữ & quản lý lịch sử (`AsyncStorage`):** Lưu toàn bộ hành trình đã kết thúc (thời gian bắt đầu, kết thúc, tổng quãng đường, số điểm ghi nhận, tọa độ cuối) trên bộ nhớ thiết bị và hỗ trợ xóa lịch sử với hộp thoại xác nhận (`Modal`).
* **Chia sẻ nhanh (`Clipboard`):** Sao chép thông tin hành trình hiện tại hoặc từng hành trình trong lịch sử vào bộ nhớ tạm chỉ với một chạm.
* **Tối ưu giao diện trên nhiều dòng điện thoại Android:** Bố cục responsive theo chiều rộng màn hình (`useWindowDimensions`), hỗ trợ hiệu ứng chạm Android (`android_ripple`), và tính toán khoảng đệm phía trên theo `StatusBar.currentHeight` để nội dung không bị che bởi thanh thông báo hệ thống hay camera nốt ruồi.

---

## 3. Cấu Trúc Thư Mục Dự Án (`C:\GPSAppExpo`)

```text
GPSAppExpo/
├── assets/               # Biểu tượng ứng dụng (icon, splash screen, adaptive-icon)
├── App.js                # Mã nguồn chính xử lý GPS, Haversine, AsyncStorage, AppState và giao diện Android
├── app.json              # Cấu hình Expo app, tên ứng dụng và Android package ID
├── eas.json              # Cấu hình EAS Build profile (preview -> buildType: "apk")
├── package.json          # Danh sách thư viện phụ thuộc chuẩn Expo SDK 58.0.0
└── README.md             # Tài liệu mô tả quy trình đóng gói APK và kết quả thực hiện
