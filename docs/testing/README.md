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
- [ ] **Bước 1:** Mở khay ứng dụng (App Drawer) thấy icon **`DangKyGC...`** -> lưu thành `screenshots/testing/android-studio/01-apk-installed-icon.png` *(tuỳ chọn bổ sung)*.
- [x] **Bước 2:** Mở app, chụp `Screen1` -> `screenshots/testing/android-studio/02-emulator-screen1.png`
- [x] **Bước 3:** Bấm **Thong tin tac gia**, chụp `Screen2` -> `screenshots/testing/android-studio/03-emulator-screen2.png`
- [x] **Bước 4:** Mở `Screen3` (`03b-emulator-screen3-form.png`), nhập thông tin & bấm **Gui dang ky (n8n)** -> nhận kết quả `Dang ky thanh cong! Ma phieu: GCN-TNUT-3625` -> `screenshots/testing/android-studio/04-emulator-screen3-result.jpg`

### B. Điện thoại thật (Samsung S23 Ultra) & MIT App Inventor (Bản nối n8n mới nhất)
- [x] **Bước 1:** Mở `Screen3` tab **Designer** (có `Web1`) -> `screenshots/testing/mit-app-inventor/01-screen3-designer-web1.jpg`
- [x] **Bước 2:** Mở `Screen3` tab **Blocks** (`Web1.BuildRequestData` + `Web1.GotText`, `0` lỗi) -> `screenshots/testing/mit-app-inventor/02-screen3-blocks-buildrequestdata.jpg`
- [x] **Bước 3:** Chạy trên điện thoại **Samsung S23 Ultra** (`SM-S918B`), chụp lần lượt 3 màn hình đang chạy:
  - `screenshots/testing/mit-app-inventor/03-phone-screen1.png`
  - `screenshots/testing/mit-app-inventor/04-phone-screen2.png`
  - `screenshots/testing/mit-app-inventor/05-phone-screen3-n8n-success.jpg` *(hiện rõ `Dang ky thanh cong!` và `Ma phieu: GCN-TNUT-8423`)*.

### C. n8n Cloud (Workflow & Trang Admin theo dõi)
- [x] **Bước 1:** Node **`Tra Ket Qua Ve App`** (`Respond With: Text`) -> `screenshots/testing/n8n/01-workflow-respond-text.jpg`
- [x] **Bước 2:** Tab **Executions** danh sách các lượt chạy (`Succeeded`) -> `screenshots/testing/n8n/02-executions-list.jpg` & output Webhook (`02b-webhook-input.jpg`)
- [x] **Bước 3:** Chi tiết node **`Xu Ly & Sinh Ma Phieu`** (`GCN-TNUT-3625`, `Nguyen Thi Huong B (K235480106099)`) -> `screenshots/testing/n8n/03-execution-detail-student.jpg`

---

## 3. Ảnh minh chứng kiểm thử thực tế

### 1. Kết quả trên Android Studio Emulator (Pixel 6)
| Screen1 (Trang chủ) | Screen2 (Tác giả) | Screen3 (Form nhập) | Screen3 (Kết quả n8n) |
| :---: | :---: | :---: | :---: |
| ![Screen1](../../screenshots/testing/android-studio/02-emulator-screen1.png) | ![Screen2](../../screenshots/testing/android-studio/03-emulator-screen2.png) | ![Screen3 Form](../../screenshots/testing/android-studio/03b-emulator-screen3-form.png) | ![Screen3 Result](../../screenshots/testing/android-studio/04-emulator-screen3-result.jpg) |

### 2. MIT App Inventor (Bản nối n8n `Web1`)
| Screen3 Designer (`Web1`) | Screen3 Blocks (`Web1.BuildRequestData`) |
| :---: | :---: |
| ![Designer](../../screenshots/testing/mit-app-inventor/01-screen3-designer-web1.jpg) | ![Blocks](../../screenshots/testing/mit-app-inventor/02-screen3-blocks-buildrequestdata.jpg) |

### 3. n8n Cloud (Workflow & Trang Admin `Executions`)
| Node `Tra Ket Qua Ve App` (`Text`) | Danh sách `Executions` | Dữ liệu Webhook nhận vào | Chi tiết `Xu Ly & Sinh Ma Phieu` |
| :---: | :---: | :---: | :---: |
| ![Respond Text](../../screenshots/testing/n8n/01-workflow-respond-text.jpg) | ![Executions](../../screenshots/testing/n8n/02-executions-list.jpg) | ![Webhook Input](../../screenshots/testing/n8n/02b-webhook-input.jpg) | ![Detail](../../screenshots/testing/n8n/03-execution-detail-student.jpg) |

### 4. Điện thoại thật Samsung S23 Ultra (`SM-S918B`) & đối chiếu trên n8n
| Screen1 (Trang chủ) | Screen2 (Tác giả) | Screen3 (Kết quả n8n) |
| :---: | :---: | :---: |
| ![Phone Screen1](../../screenshots/testing/mit-app-inventor/03-phone-screen1.png) | ![Phone Screen2](../../screenshots/testing/mit-app-inventor/04-phone-screen2.png) | ![Phone Result](../../screenshots/testing/mit-app-inventor/05-phone-screen3-n8n-success.jpg) |

| n8n Webhook nhận từ S23 Ultra | Chi tiết `Xu Ly & Sinh Ma Phieu` | Node `Tra Ket Qua Ve App` |
| :---: | :---: | :---: |
| ![Phone Webhook](../../screenshots/testing/n8n/04-phone-webhook-input.jpg) | ![Phone Detail](../../screenshots/testing/n8n/05-phone-execution-detail.jpg) | ![Phone Respond](../../screenshots/testing/n8n/06-phone-respond-text.jpg) |

---

## 4. Lệnh Git sau khi copy ảnh & xuất file mới

```bat
git add app/ build/ screenshots/ docs/
git commit -m "docs(testing): bo sung anh kiem thu Android Studio, MIT App Inventor va n8n"
git push
```
