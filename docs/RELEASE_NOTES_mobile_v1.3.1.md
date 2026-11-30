# AuraFlix Mobile v1.3.1 — Ký bằng release key chính thức

> 30/11/2026 · APK: `AuraFlixMobile-1.3.1.apk` · versionCode 8
> Hướng dẫn: [`CAST.md`](CAST.md) · Cần **AuraFlix TV v1.4.1** để có đầy đủ tính năng quản lý thiết bị.

Bản v1.3.1 giữ nguyên tính năng của v1.3.0 (tự kết nối lại TV, nhớ nhiều TV) và **ký bằng
release keystore riêng** thay cho debug keystore.

## ⚠️ Quan trọng khi nâng cấp

Bản v1.3.0 trở về trước được ký bằng **debug keystore**. Android không cho cài đè APK khác chữ ký,
nên khi chuyển sang bản v1.3.1:

1. **Gỡ app AuraFlix Mobile cũ** trên điện thoại.
2. Cài `AuraFlixMobile-1.3.1.apk`.
3. Dữ liệu cục bộ (lịch sử xem, yêu thích, TV đã ghép cặp) sẽ **mất** — đây là giới hạn của Android
   khi đổi chữ ký, không có cách giữ lại.
4. Từ v1.3.1 trở đi, các bản sau có thể cài đè bình thường.

Nếu cài bằng ADB, dùng `adb uninstall com.auraflix.mobile` trước rồi
`adb install AuraFlixMobile-1.3.1.apk`.

## Có gì mới

- **Ký release key riêng** thay cho debug key — tránh cảnh báo “debug certificate” và tránh ai đó
  dùng debug key công khai để ký giả bản cập nhật.
- Giữ đầy đủ tính năng v1.3.0:
  - Tự kết nối lại TV đã lưu khi mở app, không hỏi PIN nếu token còn hiệu lực.
  - Nhớ nhiều TV; mục **TV đã lưu** để chọn lại hoặc xoá.
  - TV đổi IP: tự quét LAN và khớp theo ID thiết bị.
  - TV xoá thiết bị/đổi PIN: báo rõ và cho nhập PIN lại.
  - Sửa lỗi nhập IP thủ công.

## Thông tin bản phát hành

| | |
|---|---|
| Phiên bản | 1.3.1 (versionCode 8) |
| Dung lượng | 3.17 MB |
| SHA-256 | `66DDCD9253DF06F23EB67DCDCBF3B4446F053CE544F4798B5D5261192BC4872B` |
| Chữ ký | Release key `CN=AuraFlix, OU=Release, O=AuraFlix, L=Hanoi, ST=Hanoi, C=VN` |
| Cert SHA-256 | `787968A3A2F834C25125DBBC567E640554561BE42212865ED2EC203EA0AA6911` |

## Yêu cầu

- TV chạy **AuraFlix TV v1.4.1** trở lên để có đầy đủ tính năng quản lý thiết bị.
- Hai thiết bị cùng mạng Wi-Fi; router không bật "AP isolation".

> Lưu ý: release key giúp giảm cảnh báo do debug certificate, nhưng Play Protect vẫn có thể
> cảnh báo khi cài APK ngoài CH Play. Hãy chỉ tải APK từ trang release chính thức và đối chiếu SHA-256.
