# Câu 1: Hiểu về MIT App Inventor — Công cụ làm app Android "dễ như ghép Lego"

Nếu bạn mới bắt đầu học lập trình di động và từng "choáng" khi thấy phải cài Android Studio nặng hàng chục GB, cấu hình SDK, rồi gõ hàng trăm dòng code Java/Kotlin chỉ để tạo một nút bấm, thì **MIT App Inventor** sinh ra là để giải quyết đúng nỗi đau đó.

---

## 1. Vì sao MIT App Inventor lại dễ dùng đến vậy?

1. **Chạy ngay trên trình duyệt — Không cần cài đặt nặng máy:**
   Chỉ cần có mạng và trình duyệt (Chrome/Edge), truy cập [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu/) là làm app được ngay. Không tốn dung lượng ổ cứng, máy cấu hình yếu vẫn chạy mượt.
2. **Thiết kế giao diện kéo-thả trực quan (Designer):**
   Muốn có nút bấm, ô nhập chữ, hay ảnh? Chỉ cần kéo từ cột bên trái thả vào màn hình điện thoại mô phỏng ở giữa. Thấy gì trên màn hình thiết kế thì khi cài lên máy sẽ ra gần như y hệt.
3. **Lập trình bằng khối lệnh (Blocks) như ghép Lego — Tạm biệt lỗi cú pháp:**
   Thay vì phải nhớ từng dấu chấm phẩy `;`, ngoặc nhọn `{}`, hay tên hàm dài ngoằng, bạn chỉ việc lắp các khối lệnh có sẵn khớp màu, khớp ngàm với nhau. Khối nào không hợp kiểu dữ liệu thì nó **không cho ghép**, nên gần như **triệt tiêu lỗi cú pháp (syntax error)**.
4. **Xem và test nhanh tức thì (AI Companion):**
   Cài app **MIT AI2 Companion** trên điện thoại Android, quét mã QR trên màn hình máy tính là bạn bấm thử app chạy thật ngay lập tức. Sửa một màu nút hay một câu chữ trên web, điện thoại tự cập nhật theo sau 1–2 giây.

---

## 2. Đối chiếu nhanh: Tại sao dễ hơn gõ code thuần từ đầu?

Ví dụ một tác vụ rất cơ bản: **Bấm nút `btnGui`, đổi chữ hiển thị trên `lblKetQua` thành `"Đã gửi thành công!"`**.

- **Nếu gõ code thuần (Android Studio + Kotlin/Java):**
  1. Tạo project Gradle, chờ sync thư viện (có thể mất vài phút và dễ lỗi phiên bản).
  2. Mở file XML (`activity_main.xml`), viết thẻ `<Button>` và `<TextView>`, căn lề ConstraintLayout/LinearLayout.
  3. Mở file Kotlin/Java (`MainActivity.kt`), khai báo `findViewById`, viết hàm `setOnClickListener { ... }`, gán `textView.text = "..."`.
  4. Chỉ cần gõ thiếu 1 dấu ngoặc hoặc sai ID là app không biên dịch được.

- **Với MIT App Inventor:**
  1. Ở tab **Designer**: Kéo `Button` và `Label` thả vào màn hình.
  2. Ở tab **Blocks**: Kéo khối `when Button1.Click do` -> ghép khối `set Label1.Text to` -> gắn khối chữ `"Đã gửi thành công!"`.
  3. **Xong trong 15 giây**, không lo sai chính tả tên hàm hay thiếu dấu chấm phẩy.

---

## 3. Bảng thuật ngữ siêu gọn

| Thuật ngữ | Giải thích dễ hiểu |
| :--- | :--- |
| **Project** | Một dự án ứng dụng hoàn chỉnh bạn đang làm (chứa toàn bộ màn hình, giao diện, hình ảnh và khối lệnh). |
| **Screen** | Một màn hình trong app (ví dụ: `Screen1` là màn hình chào mừng, `Screen2` là thông tin tác giả...). |
| **Component** | Các thành phần tạo nên app: có loại nhìn thấy được (`Button`, `TextBox`, `Label`) và loại chạy ngầm (`Web`, `Notifier`). |
| **Block** | Các khối lệnh hình mảnh ghép (màu sắc khác nhau theo chức năng) dùng để lập trình logic cho app. |
| **AIA (`.aia`)** | File **mã nguồn** của dự án MIT App Inventor. Dùng để lưu trữ, chia sẻ hoặc import ngược lại vào web để sửa tiếp. |
| **APK (`.apk`)** | File **cài đặt hoàn chỉnh** cho điện thoại/giả lập Android. Build ra là gửi cho người khác cài dùng ngay. |

---

## 4. Quy trình 6 bước chuẩn khi làm app (Top-Down)

Khi bắt tay vào làm bất kỳ ứng dụng nào trên MIT App Inventor, hãy đi đúng theo luồng tư duy **từ trên xuống dưới (top-down)** như sau:

```mermaid
flowchart LR
    S1["1. Tạo tài khoản"]
    S2["2. Tạo App - Project mới"]
    S3["3. Bắt đầu từ Screen1"]
    S4["4. Chọn Components"]
    S5["5. Sắp xếp Giao diện"]
    S6["6. Code Blocks - Top-Down"]

    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
```

> **Bảng tóm tắt nhanh (Fallback nếu trình xem không hiển thị sơ đồ Mermaid):**
>
> | Bước | Giai đoạn | Việc cần làm chính |
> | :--- | :--- | :--- |
> | 1 | **Tạo tài khoản** | Đăng nhập [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu/) bằng Gmail |
> | 2 | **Tạo App** | Bấm `+ New project`, đặt tên ngắn gọn không dấu |
> | 3 | **Screen1** | Thiết lập màn hình mở đầu, thêm `Screen2`, `Screen3` |
> | 4 | **Components** | Kéo `Label`, `Button`, `TextBox`, `Spinner`, `Web`, `Notifier` |
> | 5 | **Giao diện** | Căn giữa, chỉnh cỡ chữ, `Width = Fill parent` |
> | 6 | **Code Blocks** | Lắp khối lệnh từ tổng thể đến chi tiết (Top-Down) |

1. **Tạo tài khoản:** Đăng nhập vào [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu/) bằng tài khoản Google (Gmail).
2. **Tạo app (Start new project):** Đặt tên dự án ngắn gọn, không dấu, không khoảng trắng (ví dụ: `DangKyGCN_TNUT`).
3. **Làm việc với `Screen1`:** Đây luôn là màn hình đầu tiên mở lên khi người dùng bấm vào icon app. Nếu cần nhiều màn hình, bấm **Add Screen...** để tạo thêm.
4. **Chọn `Components`:** Xác định màn hình cần gì (nút bấm `Button`, ô nhập `TextBox`, chữ `Label`, gọi API `Web`...) và kéo từ bảng **Palette** vào. Nhớ đổi tên component cho dễ nhớ (ví dụ: `btnGui`, `txtMSSV`).
5. **Thiết kế giao diện (Properties):** Chỉnh bố cục (`VerticalArrangement`, `HorizontalArrangement`), căn giữa, màu sắc, cỡ chữ, kích thước nút cho gọn gàng, dễ nhìn.
6. **Lắp `Code Blocks` theo tư duy Top-Down:**
   - **Từ tổng thể đến chi tiết:** Xác định sự kiện chính trước (khi mở màn hình làm gì -> khi bấm nút làm gì -> khi nhận kết quả từ mạng làm gì).
   - Chia nhỏ từng chức năng thành từng cụm khối lệnh rõ ràng, dễ kiểm tra và sửa lỗi.
