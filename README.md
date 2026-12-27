# Bài tập về nhà: Phát triển ứng dụng trên thiết bị di động (MIT App Inventor + n8n)

> **Sinh viên thực hiện:** Nguyễn Phạm Đan Linh — **MSSV:** `K235480106095` — **Lớp:** `K59KTP.K01`
> **Đề tài:** Tìm hiểu MIT App Inventor & xây dựng ứng dụng Android 3 màn hình hỗ trợ **Đăng ký Giấy chứng nhận (GCN) tại `portal.tnut`** kết hợp xử lý Webhook đơn giản qua **n8n**.
> **Repository:** [npdlinh05-byte/Phat-trien-Ung-dung-tren-TBDD_Bai-tap](https://github.com/npdlinh05-byte/Phat-trien-Ung-dung-tren-TBDD_Bai-tap)

---

## Mục lục

1. [Cấu trúc thư mục dự án](#1-cấu-trúc-thư-mục-dự-án)
2. [Nội dung bài làm chi tiết](#2-nội-dung-bài-làm-chi-tiết)
3. [Hướng dẫn thao tác nhanh (Quick Start)](#3-hướng-dẫn-thao-tác-nhanh-quick-start)
4. [Checklist hoàn thiện & nộp bài](#4-checklist-hoàn-thiện--nộp-bài)

---

## 1. Cấu trúc thư mục dự án

```text
Phat-trien-Ung-dung-tren-TBDD_Bai-tap/
├── README.md                                  # Tài liệu tổng quan & hướng dẫn nhanh
├── .gitignore                                 # Loại trừ file tạm, file hệ thống, file mật khẩu/key
├── docs/
│   ├── 01-hieu-ve-mit-app-inventor.md         # Câu 1: Hiểu công cụ kiểu thực chiến & quy trình Top-Down
│   ├── 02-thiet-ke-app-3-man-hinh-gcn-n8n.md  # Câu 2: Thiết kế 3 màn hình, Blocks & luồng n8n
│   ├── 03-xu-ly-file-apk.md                   # Câu 3: Xử lý đầu ra file APK (lưu trữ, test, phân phối, bảo mật)
│   └── 04-cai-dat-chay-thu-danh-gia.md        # Câu 4: Cài giả lập, điện thoại thật, chạy thử & đánh giá
├── app/
│   ├── README.md                              # Hướng dẫn lưu file mã nguồn .aia
│   └── n8n-gcn-webhook-sample.json            # Workflow mẫu import trực tiếp vào n8n
├── build/
│   └── README.md                              # Hướng dẫn lưu file cài đặt .apk
└── screenshots/
    └── README.md                              # Hướng dẫn lưu ảnh/video minh chứng
```

---

## 2. Nội dung bài làm chi tiết

- **Câu 1 — Hiểu về MIT App Inventor:** [docs/01-hieu-ve-mit-app-inventor.md](docs/01-hieu-ve-mit-app-inventor.md)
  - Giải thích thực chiến vì sao dễ dùng (chạy trình duyệt, kéo-thả, khối lệnh Lego không lo lỗi cú pháp, test nhanh).
  - Đối chiếu ngắn với việc gõ code thuần (Android Studio / Kotlin) + bảng thuật ngữ siêu gọn (`Project`, `Screen`, `Component`, `Block`, `AIA`, `APK`).
  - Quy trình 6 bước Top-Down: Tạo tài khoản -> Tạo app -> `Screen1` -> `Components` -> Giao diện -> `Code Blocks`.
- **Câu 2 — Thiết kế App 3 màn hình (GCN `portal.tnut` + n8n):** [docs/02-thiet-ke-app-3-man-hinh-gcn-n8n.md](docs/02-thiet-ke-app-3-man-hinh-gcn-n8n.md)
  - `Screen1`: Giới thiệu bài toán + 2 nút điều hướng.
  - `Screen2`: Thông tin tác giả (Họ tên, MSSV, Lớp).
  - `Screen3`: Form nhập liệu (MSSV, Họ tên, Loại GCN, Email), nút Gửi gọi `Web` component tới n8n Webhook (hoặc mô phỏng) và hiển thị kết quả/mã phiếu.
- **Câu 3 — Xử lý đầu ra file APK:** [docs/03-xu-ly-file-apk.md](docs/03-xu-ly-file-apk.md)
  - Trả lời câu hỏi *"Kết quả được file APK -> làm gì với nó?"*: phiên bản hóa, kiểm thử, chia sẻ/phân phối, cài đặt và lưu ý bảo mật/keystore.
- **Câu 4 — Cài đặt, chạy thử & đánh giá:** [docs/04-cai-dat-chay-thu-danh-gia.md](docs/04-cai-dat-chay-thu-danh-gia.md)
  - Hướng dẫn cài đặt trên giả lập Android, điện thoại thật, bảng test case 3 màn hình và nhận xét đánh giá kết quả.

---

## 3. Hướng dẫn thao tác nhanh (Quick Start)

1. **Thiết lập n8n (tùy chọn nếu chạy online):**
   - Mở n8n -> chọn **Import from File** -> chọn [app/n8n-gcn-webhook-sample.json](app/n8n-gcn-webhook-sample.json).
   - Bật **Active** cho workflow và copy URL Webhook (`POST .../webhook/dang-ky-gcn`).
2. **Tạo app trên MIT App Inventor:**
   - Truy cập [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu/) -> Tạo project mới.
   - Làm theo hướng dẫn từng màn hình và từng khối lệnh trong [docs/02-thiet-ke-app-3-man-hinh-gcn-n8n.md](docs/02-thiet-ke-app-3-man-hinh-gcn-n8n.md).
3. **Xuất file & chạy thử:**
   - Xuất mã nguồn: `Projects -> Export selected project (.aia) to my computer` -> lưu vào `app/`.
   - Xuất file cài đặt: `Build -> Android App (.apk)` -> lưu vào `build/`.
   - Cài file `.apk` lên giả lập và điện thoại thật, test đủ 3 màn hình, chụp ảnh lưu vào `screenshots/`.

---

## 4. Checklist hoàn thiện & nộp bài

- [x] Hoàn thiện tài liệu Câu 1, Câu 2, Câu 3, Câu 4 trong thư mục `docs/`
- [x] Có file workflow n8n mẫu `app/n8n-gcn-webhook-sample.json` (không chứa mật khẩu thật)
- [x] Có `.gitignore` và `README.md` mạch lạc
- [ ] Xuất và đưa file mã nguồn `.aia` từ MIT App Inventor vào thư mục `app/` *(Tự bổ sung sau khi thao tác trên web)*
- [ ] Xuất và đưa file cài đặt `.apk` vào thư mục `build/` *(Tự bổ sung sau khi build)*
- [ ] Chụp ảnh/quay video chạy thử trên giả lập & điện thoại thật lưu vào `screenshots/` và cập nhật link ảnh trong `docs/04-cai-dat-chay-thu-danh-gia.md`
- [x] Điền thông tin cá nhân (Nguyễn Phạm Đan Linh - K235480106095 - K59KTP.K01) vào tài liệu `Screen2` (nhớ nhập tương tự khi tạo `Screen2` trên MIT App Inventor)
