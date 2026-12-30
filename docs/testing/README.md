# Hướng dẫn Kiểm thử & Chụp ảnh minh chứng (Android Studio, MIT App Inventor, n8n)

Tài liệu này tổng hợp khung thư mục, quy ước đặt tên file ảnh và checklist chụp màn hình từng bước cho 3 môi trường kiểm thử mới nhất (sau khi đã nối `Screen3` với n8n qua `Web1.BuildRequestData` và cấu hình n8n trả về `Text`).

---

## 1. Cấu trúc thư mục kiểm thử

```text
screenshots/
├── 01-screen1-blocks.jpg ... 06-screen3-designer.jpg   # Bộ ảnh Designer & Blocks bản v1 (giữ nguyên)
└── testing/                                            # Bộ ảnh kiểm thử mới nhất
    ├── android-studio/                                 # 1. Laptop - Android Studio Emulator (Pixel 6)
    │   ├── 01-apk-installed-icon.png                   #    Icon DangKyGC... sau khi cài APK
    │   ├── 02-emulator-screen1.png                     #    Screen1 trên máy ảo
    │   ├── 03-emulator-screen2.png                     #    Screen2 trên máy ảo
    │   └── 04-emulator-screen3-result.png              #    Screen3 sau khi bấm Gửi & nhận kết quả n8n
    ├── mit-app-inventor/                               # 2. Điện thoại & MIT App Inventor (bản nối n8n)
    │   ├── 01-screen3-designer-web1.png                #    Screen3 Designer có component Web1
    │   ├── 02-screen3-blocks-buildrequestdata.png      #    Screen3 Blocks dùng Web1.BuildRequestData
    │   ├── 03-phone-screen1.png                        #    Chạy trên điện thoại - Screen1
    │   ├── 04-phone-screen2.png                        #    Chạy trên điện thoại - Screen2
    │   └── 05-phone-screen3-n8n-success.png            #    Chạy trên điện thoại - Screen3 hiện "Dang ky thanh cong!"
    └── n8n/                                            # 3. Server Admin - n8n Cloud
        ├── 01-workflow-respond-text.png                #    Node "Tra Ket Qua Ve App" (Respond With: Text)
        ├── 02-executions-list.png                      #    Tab Executions hiển thị danh sách lượt chạy
        └── 03-execution-detail-student.png             #    Chi tiết node "Xu Ly & Sinh Ma Phieu" (MSSV, Họ tên, Mã phiếu)
```

---

## 2. Checklist chụp ảnh từng bước

### A. Laptop — Android Studio Emulator (Pixel 6)
- [ ] **Bước 1:** Mở **Android Studio -> Device Manager -> Pixel 6**, kéo-thả file `build/DangKyGCN_TNUTV1.apk` bản mới vào màn hình máy ảo.
  - Vuốt lên mở khay ứng dụng (App Drawer) thấy icon **`DangKyGC...`** -> bấm nút **📷 (Take Screenshot)** trên thanh công cụ bên phải máy ảo -> lưu thành `screenshots/testing/android-studio/01-apk-installed-icon.png`.
- [ ] **Bước 2:** Mở app, chụp `Screen1` -> lưu thành `screenshots/testing/android-studio/02-emulator-screen1.png`.
- [ ] **Bước 3:** Bấm **Thong tin tac gia**, chụp `Screen2` -> lưu thành `screenshots/testing/android-studio/03-emulator-screen2.png`.
- [ ] **Bước 4:** Bấm **Quay lai** -> **Vao dang ky GCN**, nhập `K235480106095`, `Nguyen Pham Dan Linh`, chọn loại GCN, nhập `npdlinh05@gmail.com` -> bấm **Gui dang ky (n8n)** -> ẩn bàn phím -> chụp kết quả `Dang ky thanh cong!` -> lưu thành `screenshots/testing/android-studio/04-emulator-screen3-result.png`.

### B. Điện thoại thật & MIT App Inventor (Bản nối n8n mới nhất)
- [ ] **Bước 1:** Trên web [ai2a.appinventor.mit.edu](https://ai2a.appinventor.mit.edu/), mở `Screen3` tab **Designer** (thấy `Web1` ở mục Non-visible components) -> chụp lưu thành `screenshots/testing/mit-app-inventor/01-screen3-designer-web1.png`.
- [ ] **Bước 2:** Chuyển sang `Screen3` tab **Blocks** (thấy rõ `Web1.BuildRequestData` + `when Web1.GotText` + `0` lỗi) -> chụp lưu thành `screenshots/testing/mit-app-inventor/02-screen3-blocks-buildrequestdata.png`.
- [ ] **Bước 3:** Kết nối điện thoại qua **MIT AI2 Companion** (hoặc cài `.apk` bản mới), chụp lần lượt 3 màn hình đang chạy:
  - `screenshots/testing/mit-app-inventor/03-phone-screen1.png`
  - `screenshots/testing/mit-app-inventor/04-phone-screen2.png`
  - `screenshots/testing/mit-app-inventor/05-phone-screen3-n8n-success.png` *(ẩn bàn phím để thấy trọn dòng `Dang ky thanh cong!` và `Ma phieu: GCN-TNUT-xxxx`)*.

### C. n8n Cloud (Workflow & Trang Admin theo dõi)
- [ ] **Bước 1:** Mở `dan-linh25.app.n8n.cloud` -> tab **Editor** -> mở node **`Tra Ket Qua Ve App`** (đang chọn `Respond With: Text`) -> chụp lưu thành `screenshots/testing/n8n/01-workflow-respond-text.png`.
- [ ] **Bước 2:** Chuyển sang tab **Executions** -> chụp danh sách các lượt đăng ký thành công (`Succeeded`) -> lưu thành `screenshots/testing/n8n/02-executions-list.png`.
- [ ] **Bước 3:** Bấm vào lượt chạy mới nhất -> bấm đúp node **`Xu Ly & Sinh Ma Phieu`** để hiện bảng dữ liệu `ma_phieu`, `sinh_vien`, `loai_gcn`, `email` -> chụp lưu thành `screenshots/testing/n8n/03-execution-detail-student.png`.

---

## 3. Khung chèn ảnh Markdown (bỏ comment `<!-- ... -->` sau khi copy ảnh)

Sau khi copy ảnh đúng tên vào các thư mục trên, bạn chỉ cần bỏ dấu `<!--` và `-->` ở đoạn dưới đây (hoặc báo mình để mình mở comment giúp):

```markdown
### 1. Kết quả trên Android Studio Emulator (Pixel 6)
| Icon cài đặt APK | Screen1 | Screen2 | Screen3 (Kết quả n8n) |
| :---: | :---: | :---: | :---: |
| ![Icon APK](../../screenshots/testing/android-studio/01-apk-installed-icon.png) | ![Screen1](../../screenshots/testing/android-studio/02-emulator-screen1.png) | ![Screen2](../../screenshots/testing/android-studio/03-emulator-screen2.png) | ![Screen3](../../screenshots/testing/android-studio/04-emulator-screen3-result.png) |

### 2. MIT App Inventor (Bản nối n8n) & Điện thoại thật
| Screen3 Designer (Web1) | Screen3 Blocks (BuildRequestData) | Điện thoại - Screen3 Kết quả |
| :---: | :---: | :---: |
| ![Designer](../../screenshots/testing/mit-app-inventor/01-screen3-designer-web1.png) | ![Blocks](../../screenshots/testing/mit-app-inventor/02-screen3-blocks-buildrequestdata.png) | ![Phone Result](../../screenshots/testing/mit-app-inventor/05-phone-screen3-n8n-success.png) |

### 3. n8n Cloud (Workflow & Admin Executions)
| Node Respond Text | Danh sách Executions | Chi tiết sinh viên đăng ký |
| :---: | :---: | :---: |
| ![Respond Text](../../screenshots/testing/n8n/01-workflow-respond-text.png) | ![Executions](../../screenshots/testing/n8n/02-executions-list.png) | ![Detail](../../screenshots/testing/n8n/03-execution-detail-student.png) |
```

---

## 4. Lệnh Git sau khi copy ảnh & xuất file mới

```bat
git add app/ build/ screenshots/ docs/
git commit -m "docs(testing): bo sung anh kiem thu Android Studio, MIT App Inventor va n8n"
git push
```
