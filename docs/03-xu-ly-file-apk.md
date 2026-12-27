# Câu 3: Kết quả được file APK — Làm gì với nó?

Sau khi thiết kế và ghép khối lệnh xong trên MIT App Inventor, bạn chọn **Build -> Android App (.apk)** để hệ thống đóng gói toàn bộ dự án thành một file `.apk` duy nhất (ví dụ: `DangKyGCN_TNUT_v1.0.apk`).

Vậy có file `.apk` trong tay rồi thì **làm gì tiếp theo?** Dưới đây là 5 việc chuẩn cần làm với file APK đầu ra:

---

## 1. Lưu trữ & Phiên bản hóa (Versioning)

- **Đặt tên rõ ràng theo phiên bản:** Không để tên mặc định dễ nhầm lẫn khi sửa nhiều lần. Nên đặt theo quy tắc `<TenApp>_v<PhienBan>_<Ngay>.apk` (ví dụ: `DangKyGCN_TNUT_v1.0.apk`, `DangKyGCN_TNUT_v1.1.apk`).
- **Lưu trữ song song cả `.aia` và `.apk`:**
  - File `.apk` chỉ để **cài và chạy**, không mở ngược lại để sửa code được.
  - File `.aia` mới là **mã nguồn** để import lại vào MIT App Inventor khi cần chỉnh sửa.
  - Trong repo này: đặt `.aia` vào thư mục `app/` và `.apk` vào thư mục `build/`.

## 2. Kiểm thử (Testing) trên nhiều môi trường

Trước khi gửi cho người khác hoặc nộp bài, phải cài file `.apk` để chạy thử thực tế (khác với chạy qua AI2 Companion vì APK là bản đóng gói độc lập):
- **Kiểm thử trên máy ảo / giả lập Android** (LDPlayer, BlueStacks, NoxPlayer hoặc Android Studio Emulator) để chụp ảnh/quay video báo cáo dễ dàng trên máy tính.
- **Kiểm thử trên điện thoại Android thật** để kiểm tra độ mượt, kích thước chữ, bàn phím ảo có che mất nút bấm hay không, và kết nối mạng 4G/Wi-Fi khi gọi Webhook n8n.

## 3. Chia sẻ & Phân phối (Distribution)

- **Gửi trực tiếp (Sideload):** Gửi file `.apk` qua Zalo, Telegram, Google Drive, hoặc tải lên GitHub (`build/` hoặc GitHub Releases) để giảng viên/bạn bè tải về cài đặt nhanh.
- **Tạo mã QR tải nhanh:** Trên MIT App Inventor, ngay sau khi Build xong sẽ có tùy chọn hiển thị mã QR (tồn tại trong thời gian ngắn) để quét tải trực tiếp xuống điện thoại.
- **Phát hành lên cửa hàng (Google Play):** Nếu muốn đưa lên Google Play Store chính thức, hiện nay Google yêu cầu định dạng **AAB (`.aab` - Android App Bundle)** thay vì `.apk` (MIT App Inventor cũng hỗ trợ `Build -> Android App (.aab)`).

## 4. Cài đặt lên thiết bị

- Vì file `.apk` tải trực tiếp không qua Google Play, khi cài đặt trên Android cần **cấp quyền cài ứng dụng từ nguồn không xác định (Install unknown apps)** cho trình duyệt hoặc trình quản lý file.
- Chi tiết từng bước cài đặt trên giả lập và điện thoại thật xem tại [04-cai-dat-chay-thu-danh-gia.md](04-cai-dat-chay-thu-danh-gia.md).

## 5. Lưu ý về Bảo mật & Ký ứng dụng (App Signing)

- **Chữ ký số (Keystore):** MIT App Inventor mặc định tự tạo và dùng một **keystore** gắn với tài khoản Google của bạn để ký file `.apk`. Nếu bạn đổi tài khoản Google khác để build cùng một app, Android sẽ báo lỗi xung đột chữ ký nếu cài đè lên bản cũ (phải gỡ bản cũ ra mới cài được bản mới).
- **Sao lưu Keystore khi phát hành thật:** Nếu có ý định nâng cấp app lâu dài, vào `Projects -> Export keystore` để sao lưu khóa ký, tránh mất quyền cập nhật app.
- **Không nhúng thông tin nhạy cảm vào APK:** File `.apk` có thể bị giải nén/dịch ngược dễ dàng. Tuyệt đối **không lưu mật khẩu thật của `portal.tnut`**, API key bí mật hay token quản trị trực tiếp trong các khối lệnh (Blocks). Mọi xác thực nhạy cảm (nếu có) phải nằm ở phía server/n8n.
