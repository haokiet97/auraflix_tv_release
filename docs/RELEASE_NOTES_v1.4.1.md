# AuraFlix TV v1.4.1 — Ký bằng release key chính thức

Ứng dụng xem phim cho Android TV / TV Box. Bản v1.4.1 giữ nguyên tính năng của v1.4.0
(nhớ thiết bị điều khiển, quản lý danh sách thiết bị) và **ký bằng release keystore riêng**
thay cho debug keystore.

## Thông tin bản phát hành

| | |
|---|---|
| Phiên bản | 1.4.1 (versionCode 9) |
| Tệp | `AuraFlixTV-1.4.1.apk` |
| Dung lượng | 3.07 MB |
| SHA-256 | `458F328E58D6AB578E81BCFB39FB82E4798E867E49F61418CFE2D098C839D0A3` |
| Chữ ký | Release key `CN=AuraFlix, OU=Release, O=AuraFlix, L=Hanoi, ST=Hanoi, C=VN` |
| Cert SHA-256 | `787968A3A2F834C25125DBBC567E640554561BE42212865ED2EC203EA0AA6911` |
| Yêu cầu | Android 5.0 (API 21) trở lên · không cần Google Play Services · không cần root |
| App đi kèm | AuraFlix Mobile **v1.3.1** (`AuraFlixMobile-1.3.1.apk`) |

## ⚠️ Quan trọng khi nâng cấp

Bản v1.4.0 trở về trước được ký bằng **debug keystore**. Android không cho cài đè APK khác chữ ký,
nên khi chuyển sang bản v1.4.1:

1. **Gỡ app AuraFlix TV cũ** trên TV box.
2. Cài `AuraFlixTV-1.4.1.apk`.
3. Dữ liệu cục bộ (lịch sử xem, yêu thích, TV đã ghép cặp) sẽ **mất** — đây là giới hạn của Android
   khi đổi chữ ký, không có cách giữ lại.
4. Từ v1.4.1 trở đi, các bản sau có thể cài đè bình thường.

Nếu cài bằng ADB, dùng `adb uninstall com.auraflix.tv` trước rồi `adb install AuraFlixTV-1.4.1.apk`.

## Có gì mới

- **Ký release key riêng** thay cho debug key — tránh cảnh báo “debug certificate” và tránh ai đó
  dùng debug key công khai để ký giả bản cập nhật.
- Giữ đầy đủ tính năng v1.4.0:
  - TV nhớ danh sách thiết bị đã ghép (ID, tên, IP, token, lần cuối).
  - Cài đặt TV có danh sách thiết bị, xoá từng thiết bị / xoá tất cả / đổi PIN.
  - Điện thoại đã ghép tự kết nối lại bằng token, không nhập PIN lại.
  - Tương thích dữ liệu token cũ khi nâng cấp từ bản trước.

## Tương thích

- Hoạt động tốt nhất cùng **AuraFlix Mobile v1.3.1**.
- Mobile v1.3.0 trở lên vẫn điều khiển được; Mobile cũ hơn vẫn dùng được các lệnh cơ bản.

## Kiểm thử

- 22/22 unit test pass.
- Build release R8 + shrink thành công.
- Đã xác minh chữ ký bằng `apksigner verify --print-certs`:
  `CN=AuraFlix, OU=Release, O=AuraFlix, L=Hanoi, ST=Hanoi, C=VN`.
- Cần thử thêm trên TV box thật: gỡ bản debug cũ, cài bản mới, ghép cặp lại một lần.

> Lưu ý: release key giúp giảm cảnh báo do debug certificate, nhưng Play Protect vẫn có thể
> cảnh báo khi cài APK ngoài CH Play. Hãy chỉ tải APK từ trang release chính thức và đối chiếu SHA-256.
