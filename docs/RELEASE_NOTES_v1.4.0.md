# AuraFlix TV v1.4.0 — Nhớ thiết bị điều khiển, không nhập PIN lại

Ứng dụng xem phim cho Android TV / TV Box. Bản v1.4.0 nâng cấp phần **điều khiển bằng điện thoại**:
TV nhớ các thiết bị đã ghép cặp, tự cho phép kết nối lại bằng token và có danh sách thiết bị để xoá.

## Thông tin bản phát hành

| | |
|---|---|
| Phiên bản | 1.4.0 (versionCode 8) |
| Tệp | `AuraFlixTV-1.4.0.apk` |
| Dung lượng | 3.07 MB |
| SHA-256 | `29F5F49FCA3DF7ABB59BE984AD12E478CCB291E9AC254C5C406AA08A5D5753C2` |
| Yêu cầu | Android 5.0 (API 21) trở lên · không cần Google Play Services · không cần root |
| App đi kèm | AuraFlix Mobile **v1.3.0** (`AuraFlixMobile-1.3.0.apk`) |

## Có gì mới

### 📱 TV nhớ thiết bị đã kết nối

- TV lưu danh sách điện thoại đã ghép cặp: **ID ổn định, tên, IP, token và lần cuối kết nối**.
- Điện thoại đã có trong danh sách **tự kết nối lại bằng token**, không cần nhập PIN mỗi lần mở app.
- Điện thoại đổi IP hoặc TV đổi IP (DHCP) vẫn nhận ra nhau qua ID thiết bị.

### 🗂️ Quản lý thiết bị trong Cài đặt TV

- Mục **Cài đặt → Điều khiển bằng điện thoại** hiển thị danh sách thiết bị đã kết nối.
- **Xoá** từng thiết bị: chỉ thu hồi token của thiết bị đó, các thiết bị khác vẫn điều khiển được.
- **Xoá tất cả**: thu hồi toàn bộ token, giữ nguyên PIN.
- **Đổi PIN**: tạo PIN mới và xoá toàn bộ thiết bị — dùng khi nghi có người lạ truy cập.
- Thiết bị bị xoá hoặc sau khi đổi PIN sẽ phải nhập PIN lại.

### 🔄 Tương thích dữ liệu cũ

- Token của bản cũ được tự động chuyển thành mục **"Thiết bị cũ"** trong danh sách, không làm mất
  quyền điều khiển hiện có.
- Không cần ghép cặp lại sau khi nâng cấp.

## Tương thích

- Hoạt động tốt nhất cùng **AuraFlix Mobile v1.3.0** (tự kết nối lại, nhớ nhiều TV).
- Điện thoại dùng Mobile v1.2.0 vẫn điều khiển được như cũ, nhưng chưa có tự kết nối lại và
  danh sách nhiều TV.
- Server LAN, PIN và các thiết bị đã ghép cặp **giữ nguyên** khi nâng cấp.

## Nâng cấp

Từ v1.1.x / v1.2.0 / v1.3.0: **Cài đặt → Cập nhật ứng dụng → Cập nhật ngay**
(giữ nguyên lịch sử, yêu thích, cài đặt, PIN và danh sách thiết bị đã ghép).

## Kiểm thử

- 22/22 unit test pass (gồm 9 test giao thức cast).
- Build release: R8 + shrink thành công, ký bằng keystore gói cài đặt hiện hành (nâng cấp tại chỗ).
- Cần thử thêm trên TV box + điện thoại thật: mở app Mobile lần hai không hỏi PIN, xoá thiết bị
  trên TV rồi kiểm tra điện thoại phải nhập PIN lại.
