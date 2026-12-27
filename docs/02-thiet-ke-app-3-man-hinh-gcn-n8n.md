# Câu 2: Thiết kế App 3 màn hình — Đăng ký Giấy chứng nhận (GCN) tại portal.tnut qua n8n

## 1. Mục tiêu bài toán & Kiến trúc tổng quan

- **Bài toán:** Xây dựng ứng dụng Android bằng **MIT App Inventor** gồm **3 màn hình**, hỗ trợ sinh viên gửi yêu cầu **Đăng ký Giấy chứng nhận (GCN)** (ví dụ: GCN sinh viên, GCN hoàn thành chương trình, GCN bảng điểm...) tại `portal.tnut` thông qua một luồng xử lý kéo-thả đơn giản trên **n8n** (Webhook).
- **Nguyên tắc thiết kế (gọn & an toàn):**
  - Tập trung vào việc nắm vững cách tạo giao diện, chuyển màn hình và ghép khối lệnh trên MIT App Inventor.
  - Luồng n8n chỉ làm nhiệm vụ tiếp nhận dữ liệu JSON từ app, kiểm tra hợp lệ cơ bản, sinh mã phiếu đăng ký mô phỏng (hoặc chuyển tiếp sang bước xử lý nội bộ), rồi trả kết quả về app.
  - **Tuyệt đối không lưu mật khẩu thật của `portal.tnut`** trong app (`.aia`/`.apk`) hay trong file workflow n8n.

```text
┌──────────────────────┐       ┌──────────────────────┐
│       Screen1        │──────▶│       Screen2        │
│  Giới thiệu bài toán │       │  Thông tin tác giả   │
│  [Đăng ký GCN]       │       │  (Họ tên, MSSV, Lớp) │
│  [Thông tin tác giả] │       └──────────────────────┘
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐   HTTP POST (JSON)   ┌──────────────────────┐
│       Screen3        │─────────────────────▶│     n8n Webhook      │
│  Form nhập + Output  │◀─────────────────────│  Kiểm tra & sinh mã  │
└──────────────────────┘   JSON Response      └──────────────────────┘
```

---

## 2. Cấu trúc thư mục dự án đề xuất

```text
Phat-trien-Ung-dung-tren-TBDD_Bai-tap/
├── README.md                                  # Tổng quan, mục lục, hướng dẫn nhanh & checklist nộp bài
├── .gitignore                                 # Bỏ qua file tạm, file hệ thống, file secret (.env, .key)
├── docs/                                      # Toàn bộ tài liệu hướng dẫn & báo cáo
│   ├── 01-hieu-ve-mit-app-inventor.md         # Câu 1: Hiểu công cụ & quy trình Top-Down
│   ├── 02-thiet-ke-app-3-man-hinh-gcn-n8n.md  # Câu 2: Chi tiết 3 màn hình, Blocks & n8n
│   ├── 03-xu-ly-file-apk.md                   # Câu 3: Xuất APK & các bước xử lý đầu ra
│   └── 04-cai-dat-chay-thu-danh-gia.md        # Câu 4: Cài giả lập, điện thoại thật & đánh giá
├── app/                                       # Mã nguồn MIT App Inventor (.aia) & workflow n8n (.json)
│   └── n8n-gcn-webhook-sample.json            # Workflow mẫu import vào n8n
├── build/                                     # File cài đặt Android (.apk) xuất từ App Inventor
└── screenshots/                               # Ảnh chụp Designer, Blocks, Emulator, Điện thoại thật
```

---

## 3. Chi tiết thiết kế từng màn hình (Designer & Blocks)

### Màn hình 1: `Screen1` (Trang chủ / Giới thiệu bài toán)

#### A. Giao diện (Designer)
Thiết lập `Screen1.AlignHorizontal = Center`, `Screen1.Title = "Đăng ký GCN - TNUT"`.

| Component | Tên (Rename) | Thuộc tính chính |
| :--- | :--- | :--- |
| `Label` | `lblTieuDe` | `Text`: `"HỆ THỐNG ĐĂNG KÝ GCN"`, `FontBold = true`, `FontSize = 20` |
| `Label` | `lblGioiThieu` | `Text`: `"Ứng dụng hỗ trợ đăng ký Giấy chứng nhận tại portal.tnut kết hợp xử lý tự động qua n8n Webhook."` |
| `Button` | `btnVaoDangKy` | `Text`: `"Vào đăng ký GCN"`, `Width = Fill parent`, `BackgroundColor = Blue`, `TextColor = White` |
| `Button` | `btnTacGia` | `Text`: `"Thông tin tác giả"`, `Width = Fill parent` |

#### B. Khối lệnh (Blocks)
```text
when btnVaoDangKy.Click do
    open another screen (screenName: "Screen3")

when btnTacGia.Click do
    open another screen (screenName: "Screen2")
```

---

### Màn hình 2: `Screen2` (Thông tin tác giả)

> Bấm **Add Screen...** trên thanh công cụ MIT App Inventor -> đặt tên `Screen2`.

#### A. Giao diện (Designer)
Thiết lập `Screen2.AlignHorizontal = Center`, `Screen2.Title = "Thông tin tác giả"`.

| Component | Tên (Rename) | Thuộc tính chính |
| :--- | :--- | :--- |
| `Label` | `lblHeaderTG` | `Text`: `"THÔNG TIN TÁC GIẢ"`, `FontBold = true`, `FontSize = 20` |
| `Label` | `lblHoTen` | `Text`: `"Họ và tên: [Điền họ tên sinh viên]"` |
| `Label` | `lblMSSV` | `Text`: `"MSSV: [Điền MSSV, VD: K235480106095]"` |
| `Label` | `lblLop` | `Text`: `"Lớp: [Điền tên lớp]"` |
| `Button` | `btnQuayLai` | `Text`: `"Quay lại trang chủ"`, `Width = Fill parent` |

#### B. Khối lệnh (Blocks)
```text
when btnQuayLai.Click do
    close screen
```
*(Dùng `close screen` thay vì `open another screen` để tránh mở chồng nhiều `Screen1` gây tốn RAM).*

---

### Màn hình 3: `Screen3` (Nhập liệu đăng ký GCN & Hiển thị kết quả)

> Bấm **Add Screen...** -> đặt tên `Screen3`.

#### A. Giao diện (Designer)
Thiết lập `Screen3.Scrollable = true`, `Screen3.Title = "Đăng ký GCN"`.

| Component | Loại | Tên (Rename) | Thuộc tính chính |
| :--- | :--- | :--- | :--- |
| Tiêu đề | `Label` | `lblTitleGCN` | `Text`: `"PHIẾU ĐĂNG KÝ GIẤY CHỨNG NHẬN"` |
| Ô nhập MSSV | `TextBox` | `txtMSSV` | `Hint`: `"Nhập MSSV (VD: K235480106095)"`, `Width = Fill parent` |
| Ô nhập Họ tên | `TextBox` | `txtHoTen` | `Hint`: `"Nhập họ và tên"`, `Width = Fill parent` |
| Chọn loại GCN | `Spinner` | `spnLoaiGCN` | `ElementsFromString`: `"GCN Sinh viên,GCN Bảng điểm,GCN Hoàn thành CT"` |
| Ô nhập Email | `TextBox` | `txtEmail` | `Hint`: `"Nhập email nhận thông báo"`, `Width = Fill parent` |
| Nút gửi/giải | `Button` | `btnGuiDangKy` | `Text`: `"Gửi đăng ký (n8n)"`, `Width = Fill parent` |
| Hiển thị Output | `Label` | `lblKetQua` | `Text`: `"Chưa có kết quả. Vui lòng nhập thông tin và bấm Gửi."` |
| Nút về trang chủ | `Button` | `btnVeTrangChu` | `Text`: `"Về trang chủ"` |
| Thành phần ẩn | `Web` | `Web1` | (Không hiển thị trên màn hình, dùng gọi API n8n) |
| Thành phần ẩn | `Notifier` | `Notifier1` | (Dùng hiện thông báo lỗi nếu nhập thiếu) |

#### B. Khối lệnh (Blocks) — Tư duy Top-Down

1. **Nút quay lại:**
   ```text
   when btnVeTrangChu.Click do
       close screen
   ```

2. **Bước 1 — Kiểm tra đầu vào & Gửi dữ liệu lên n8n Webhook khi bấm `btnGuiDangKy`:**
   ```text
   when btnGuiDangKy.Click do
       if (is empty (trim(txtMSSV.Text))) or (is empty (trim(txtHoTen.Text))) or (is empty (trim(txtEmail.Text))) then
           call Notifier1.ShowAlert (notice: "Vui lòng nhập đủ MSSV, Họ tên và Email!")
       else
           set lblKetQua.Text to "Đang gửi yêu cầu tới n8n..."
           set Web1.Url to "https://<DOMAIN_N8N_CUA_BAN>/webhook/dang-ky-gcn"
           set Web1.RequestHeaders to make a list (
               make a list ("Content-Type", "application/json")
           )
           call Web1.PostText (
               text: join (
                   "{\"mssv\":\"", trim(txtMSSV.Text),
                   "\",\"ho_ten\":\"", trim(txtHoTen.Text),
                   "\",\"loai_gcn\":\"", spnLoaiGCN.Selection,
                   "\",\"email\":\"", trim(txtEmail.Text), "\"}"
               )
           )
   ```

   > **Chế độ chạy mô phỏng (Offline / không cần server n8n):**
   > Nếu khi test nhanh không có server n8n đang bật, bạn có thể tạm bỏ phần gọi `Web1.PostText` và gán trực tiếp:
   > `set lblKetQua.Text to join ("Trạng thái: Đăng ký thành công (Mô phỏng)\nMã phiếu: GCN-TNUT-", random integer from 1000 to 9999, "\nSinh viên: ", txtHoTen.Text, " - ", spnLoaiGCN.Selection)`

3. **Bước 2 — Nhận kết quả từ n8n và hiển thị Output:**
   ```text
   when Web1.GotText (url, responseCode, responseType, responseContent) do
       if (responseCode = 200) then
           set lblKetQua.Text to join ("Kết quả từ hệ thống:\n", responseContent)
       else
           set lblKetQua.Text to join ("Lỗi kết nối n8n (Mã: ", responseCode, "). Vui lòng thử lại!")
   ```

---

## 4. Workflow n8n đi kèm (Kéo-thả 3 node siêu gọn)

Trong thư mục `app/` đã có sẵn file [n8n-gcn-webhook-sample.json](../app/n8n-gcn-webhook-sample.json). Luồng hoạt động gồm 3 node:

1. **Webhook (`POST /webhook/dang-ky-gcn`):** Nhận dữ liệu JSON (`mssv`, `ho_ten`, `loai_gcn`, `email`) từ app MIT App Inventor.
2. **Code / Set Node (Xử lý đơn giản):** Kiểm tra dữ liệu không rỗng, tạo mã phiếu `GCN-TNUT-<số ngẫu nhiên>` và thời gian tiếp nhận.
3. **Respond to Webhook:** Trả về JSON gọn nhẹ cho app hiển thị:
   ```json
   {
     "status": "Thanh cong",
     "ma_phieu": "GCN-TNUT-4821",
     "thong_bao": "Da tiep nhan yeu cau dang ky GCN cho sinh vien ..."
   }
   ```
