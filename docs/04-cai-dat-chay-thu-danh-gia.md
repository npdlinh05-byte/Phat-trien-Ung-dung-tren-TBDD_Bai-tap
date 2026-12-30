# Câu 4: Cài đặt, Chạy thử & Đánh giá kết quả

Tài liệu này hướng dẫn đầy đủ quy trình đưa file `.apk` vào chạy thực tế trên **máy ảo giả lập Android** và **điện thoại Android thật**, kèm bảng kiểm thử 3 màn hình và mẫu nhận xét đánh giá kết quả.

---

## 1. Cài đặt & chạy thử trên Giả lập Android (Emulator)

### Cách thực hiện (khuyên dùng LDPlayer / BlueStacks / NoxPlayer hoặc Android Studio Emulator)
1. Mở phần mềm giả lập Android trên máy tính và chờ màn hình chính Android khởi động xong.
2. **Cài đặt file `.apk`:**
   - **Cách nhanh nhất:** Kéo thả trực tiếp file `build/DangKyGCN_TNUTV1.apk` từ Windows Explorer vào cửa sổ giả lập.
   - **Cách dùng ADB (cho Android Studio Emulator):**
     ```powershell
     adb install .\build\DangKyGCN_TNUTV1.apk
     ```
3. Tìm biểu tượng app **Đăng ký GCN - TNUT** trên màn hình chính của giả lập và bấm mở.

### Các lỗi thường gặp trên giả lập & cách xử lý
| Lỗi gặp phải | Nguyên nhân | Cách khắc phục |
| :--- | :--- | :--- |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | Máy đã cài bản cũ ký bằng tài khoản MIT App Inventor khác | Gỡ bỏ app cũ trên giả lập rồi cài lại |
| App mở lên bị trắng màn hình hoặc văng | Giả lập chạy Android quá cũ hoặc thiếu RAM | Nâng cấu hình giả lập lên Android 9+ và tối thiểu 2GB RAM |
| Bấm "Gửi đăng ký (n8n)" báo lỗi mạng | Giả lập chưa có mạng hoặc URL Webhook n8n đang để `localhost` | Kiểm tra mạng giả lập; không dùng `localhost` trong app (dùng URL public/tunnel hoặc IP LAN) |

### Ảnh minh chứng (Giả lập Android Studio — Pixel 6)
- Giao diện `Screen1` trên giả lập: [02-emulator-screen1.png](../screenshots/testing/android-studio/02-emulator-screen1.png)
- Giao diện `Screen2` trên giả lập: [03-emulator-screen2.png](../screenshots/testing/android-studio/03-emulator-screen2.png)
- Giao diện `Screen3` & kết quả nhận từ n8n: [04-emulator-screen3-result.jpg](../screenshots/testing/android-studio/04-emulator-screen3-result.jpg)

---

## 2. Cài đặt trên Điện thoại thật Android

### Các bước cài đặt an toàn
1. Chuyển file `.apk` sang điện thoại (qua cáp USB, Google Drive, hoặc gửi qua Zalo/Telegram rồi tải về thư mục `Downloads`).
2. Mở trình quản lý tệp (Files) trên điện thoại và chạm vào file `.apk`.
3. Khi Android hiện cảnh báo *"Vì lý do bảo mật, điện thoại của bạn không được phép cài đặt ứng dụng không xác định từ nguồn này"*:
   - Bấm **Cài đặt (Settings)** -> gạt bật **Cho phép từ nguồn này (Allow from this source)**.
4. Quay lại và bấm **Cài đặt (Install)**.
5. Nếu Google Play Protect hiện hộp thoại hỏi *"Play Protect không nhận ra nhà phát triển ứng dụng này"* -> chọn **Vẫn cài đặt (Install anyway)** (vì đây là app tự build học tập, chưa đưa lên CH Play).
6. Bấm **Mở (Open)** để kiểm tra độ ổn định trên thiết bị thật.

### Ảnh minh chứng (Điện thoại thật Samsung S23 Ultra)
- `Screen1` trên điện thoại thật: [03-phone-screen1.png](../screenshots/testing/mit-app-inventor/03-phone-screen1.png)
- `Screen2` trên điện thoại thật: [04-phone-screen2.png](../screenshots/testing/mit-app-inventor/04-phone-screen2.png)
- `Screen3` kết quả gọi n8n thành công: [05-phone-screen3-n8n-success.jpg](../screenshots/testing/mit-app-inventor/05-phone-screen3-n8n-success.jpg)

---

## 3. Chạy thử & Kiểm tra đủ 3 màn hình (Test Case)

Tương tác trực tiếp trên ứng dụng vừa cài và kiểm tra từng bước:

| STT | Kịch bản kiểm thử | Kết quả mong đợi | Trạng thái |
| :--- | :--- | :--- | :--- |
| 1 | Mở app -> Quan sát `Screen1` | Hiển thị tiêu đề, mô tả bài toán đăng ký GCN tại `portal.tnut` qua n8n và đủ 2 nút bấm | [x] Đạt |
| 2 | Bấm nút **"Thông tin tác giả"** | Chuyển sang `Screen2`, hiển thị đúng Họ tên, MSSV, Lớp; bấm "Quay lại" về được `Screen1` | [x] Đạt |
| 3 | Bấm nút **"Vào đăng ký GCN"** | Chuyển sang `Screen3`, hiển thị form nhập MSSV, Họ tên, Loại GCN, Email | [x] Đạt |
| 4 | Để trống ô nhập liệu và bấm **"Gửi đăng ký (n8n)"** | Hiện thông báo `Notifier` nhắc nhập đủ thông tin, không gửi request rỗng | [x] Đạt |
| 5 | Nhập đầy đủ thông tin hợp lệ và bấm **"Gửi đăng ký (n8n)"** | Gọi thành công Webhook n8n, `lblKetQua` hiển thị trạng thái thành công và mã phiếu `GCN-TNUT-xxxx` | [x] Đạt |

### Ảnh minh chứng (3 màn hình trên MIT App Inventor & chạy thử)
- `Screen1` (Designer & Blocks): [02-screen1-designer.jpg](../screenshots/02-screen1-designer.jpg) | [01-screen1-blocks.jpg](../screenshots/01-screen1-blocks.jpg)
- `Screen2` (Designer & Blocks): [04-screen2-designer.jpg](../screenshots/04-screen2-designer.jpg) | [03-screen2-blocks.jpg](../screenshots/03-screen2-blocks.jpg)
- `Screen3` (Designer & Blocks bản nối n8n): [01-screen3-designer-web1.jpg](../screenshots/testing/mit-app-inventor/01-screen3-designer-web1.jpg) | [02-screen3-blocks-buildrequestdata.jpg](../screenshots/testing/mit-app-inventor/02-screen3-blocks-buildrequestdata.jpg)
- Toàn bộ bộ ảnh chạy thực tế trên giả lập, điện thoại thật & n8n: [docs/testing/README.md](testing/README.md).

---

## 4. Nhận xét & Đánh giá kết quả

*(Sinh viên đối chiếu kết quả chạy thực tế trên máy của mình và tinh chỉnh lại các ý dưới đây cho sát thực tế nhất):*

- **Độ mượt & Hiệu năng:**
  - Ứng dụng có dung lượng nhẹ (vài MB), thời gian khởi động nhanh, chuyển đổi giữa 3 màn hình (`Screen1` ↔ `Screen2`, `Screen1` ↔ `Screen3`) tức thì và không bị giật lag trên cả giả lập lẫn điện thoại thật.
  - Việc dùng `close screen` ở `Screen2` và `Screen3` giúp giải phóng bộ nhớ, tránh tình trạng tràn stack màn hình khi người dùng bấm qua lại nhiều lần.
- **Tính đúng đắn:**
  - Các khối lệnh kiểm tra rỗng (`trim`, `is empty`) hoạt động chính xác, ngăn được lỗi gửi thiếu MSSV/Họ tên.
  - Component `Web` gửi đúng JSON tới Webhook n8n và nhận phản hồi HTTP `200` về hiển thị lên `lblKetQua`.
- **Giao diện (UI/UX):**
  - Bố cục đơn giản, rõ ràng, cỡ chữ dễ đọc, các nút bấm chiếm hết chiều ngang (`Fill parent`) nên thao tác bằng ngón tay trên điện thoại rất thuận tiện.
  - `Screen3` có bật `Scrollable = true` nên khi bàn phím ảo bật lên vẫn cuộn xem được toàn bộ form và kết quả.
- **Hạn chế hiện tại:**
  - Giao diện mặc định của MIT App Inventor còn mang phong cách cơ bản, chưa có hiệu ứng chuyển cảnh mượt mà như ứng dụng native hiện đại.
  - Phản hồi từ n8n hiện đang hiển thị dạng chuỗi JSON/text gộp, chưa bóc tách thành từng dòng thẻ (card) đẹp mắt.
  - Chưa có cơ chế lưu lịch sử các phiếu đã đăng ký trên máy (TinyDB).
- **Hướng cải thiện tiếp theo:**
  - Dùng khối `Web1.JsonTextDecode` để tách riêng `status`, `ma_phieu`, `thoi_gian` hiển thị cho trực quan hơn.
  - Tích hợp `TinyDB` để lưu lại lịch sử các mã phiếu GCN đã đăng ký ngay trên điện thoại.
  - Trên n8n, kết nối thêm node gửi email xác nhận (Gmail/SMTP) hoặc lưu danh sách đăng ký vào Google Sheets để quản lý thực tế hơn (vẫn đảm bảo không lưu mật khẩu `portal.tnut` trong app).
