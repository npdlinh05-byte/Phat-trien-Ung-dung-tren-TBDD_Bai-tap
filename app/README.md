# Mã nguồn MIT App Inventor & Workflow n8n

Thư mục này chứa mã nguồn dự án và workflow backend của ứng dụng **Đăng ký GCN - TNUT**:

| Thành phần | Mô tả | Kích thước / Trạng thái |
| :--- | :--- | :--- |
| [DangKyGCN_TNUTV1.aia](DangKyGCN_TNUTV1.aia) | File mã nguồn dự án MIT App Inventor (định dạng nén ZIP chuẩn `.aia`) | `5,500 bytes` — Lưu trực tiếp bằng Git (không dùng LFS pointer), toàn vẹn 7/7 file thành phần |
| [n8n-gcn-webhook-sample.json](n8n-gcn-webhook-sample.json) | Workflow n8n mẫu 3 node (`Webhook` → `Code` → `Respond to Webhook`) | JSON chuẩn, import trực tiếp vào n8n |

> [!NOTE]
> **Vì sao GitHub Web không xem trước (preview) được file `.aia`?**
> File `.aia` là gói nén nhị phân (tương tự `.zip`), chứa mã giao diện (`.scm`), khối lệnh (`.bky`) và cấu hình dự án (`youngandroidproject/project.properties`). Khi bấm vào file trên GitHub, trình duyệt sẽ báo *"Binary file not shown"* hoặc hiện nút **View raw / Download** — đây là hành vi bình thường của GitHub, **không phải repo bị lỗi**.

### Hướng dẫn tải về & mở lại trên MIT App Inventor
1. Trên GitHub, bấm vào file [DangKyGCN_TNUTV1.aia](DangKyGCN_TNUTV1.aia) -> bấm nút **Download raw file** (biểu tượng mũi tên tải xuống ở góc trên bên phải khung xem file).
2. Truy cập [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu/) và đăng nhập tài khoản Google.
3. Chọn **Projects -> Import project (.aia) from my computer...** -> chọn file `DangKyGCN_TNUTV1.aia` vừa tải -> bấm **OK**.
4. Toàn bộ 3 màn hình (`Screen1`, `Screen2`, `Screen3`) cùng khối lệnh Blocks sẽ mở ra đầy đủ để chỉnh sửa hoặc build lại `.apk`.

<details>
<summary>Cấu trúc bên trong file DangKyGCN_TNUTV1.aia (đã kiểm tra toàn vẹn)</summary>

```text
DangKyGCN_TNUTV1.aia (ZIP archive - 5,500 bytes)
├── youngandroidproject/
│   └── project.properties
└── src/appinventor/ai_arianetownelind/DangKyGCN_TNUTV1/
    ├── Screen1.scm & Screen1.bky
    ├── Screen2.scm & Screen2.bky
    └── Screen3.scm & Screen3.bky
```

</details>
