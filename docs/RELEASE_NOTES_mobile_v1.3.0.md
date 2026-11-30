# AuraFlix Mobile v1.3.0 — Tự kết nối lại TV, nhớ nhiều TV

> 30/11/2026 · APK: `AuraFlixMobile-1.3.0.apk` · versionCode 7
> Hướng dẫn: [`CAST.md`](CAST.md) · Cần **AuraFlix TV v1.4.0** để có danh sách thiết bị trên TV.

## Có gì mới

- **Tự kết nối lại khi mở app**: điện thoại dùng token đã lưu để vào thẳng bộ điều khiển TV,
  không còn bắt nhập mã PIN mỗi lần mở app.
- **Nhớ nhiều TV**: màn *Kết nối TV* có mục **TV đã lưu** để chọn lại hoặc xoá từng TV.
- **Tự tìm lại TV khi đổi IP**: nếu IP của TV thay đổi (DHCP), app quét LAN và khớp theo ID thiết bị.
- **Chỉ hỏi PIN khi cần**: TV đã xoá thiết bị hoặc đổi PIN thì app báo rõ và cho nhập PIN lại.
- **Sửa lỗi nhập IP thủ công**: endpoint `/info` trước đây luôn trả rỗng, nay kiểm tra đúng TV AuraFlix.

## Sửa lỗi

- Không còn màn nhập PIN bắt buộc khi TV đã có trong danh sách đã lưu.
- Giữ nguyên danh sách TV đã ghép khi nâng cấp từ bản cũ.

## Yêu cầu

- TV chạy **AuraFlix TV v1.4.0** trở lên để xoá/quản lý thiết bị trên TV.
- TV v1.3.0 vẫn điều khiển được, nhưng TV chưa có danh sách thiết bị chi tiết.
- Hai thiết bị cùng mạng Wi-Fi; router không bật "AP isolation".

## Nâng cấp

Cài đè APK v1.3.0 (hoặc *Cài đặt → Cập nhật* trong app Mobile); dữ liệu xem tiếp, yêu thích,
cài đặt và TV đã ghép cặp được giữ nguyên.

SHA-256:

```text
DC48AA588AB590FE7D7097CA5613C5E8FCC9B1625088B19417793089513644BF
```
