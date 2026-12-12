# Web Bán Mật Ong (Mona Honey)

Dự án website thương mại điện tử bán mật ong được xây dựng bằng **ASP.NET Core MVC (.NET 10)** kết hợp **Tailwind CSS** và **Font Awesome 6**.

---

## Công nghệ sử dụng

- **Backend / Framework:** ASP.NET Core MVC (`.NET 10.0`)
- **Frontend Styling:** Tailwind CSS (CDN)
- **Icons:** Font Awesome `6.5.1`
- **Kiến trúc View:** Chia nhỏ thành các Partial View (`components/layouts`, `components/section`) dễ bảo trì và tái sử dụng.

---

## Cấu trúc thư mục chính

```text
MyMvcApp/
├── Controllers/
│   └── HomeController.cs          # Controller trang chủ
├── Models/
│   ├── ErrorViewModel.cs
│   └── Product.cs                 # Model sản phẩm
├── Views/
│   ├── Shared/
│   │   └── _Layout.cshtml         # Layout chính tích hợp Tailwind CSS & Font Awesome
│   ├── components/
│   │   ├── layouts/
│   │   │   ├── header.cshtml      # Header + thanh tìm kiếm + menu desktop & mobile drawer
│   │   │   └── footer.cshtml      # Footer 4 cột + form đăng ký nhận tin
│   │   └── section/
│   │       ├── hero.cshtml        # Banner Hero trang chủ
│   │       ├── listbank.cshtml    # Danh sách thẻ voucher ưu đãi & nút lưu mã
│   │       └── products.cshtml    # Lưới sản phẩm "Mật ong nhập khẩu"
│   └── Home/
│       └── Index.cshtml           # Trang chủ ghép các section
└── wwwroot/
    └── images/                    # Hình ảnh minh họa sản phẩm
```

---

## Tính năng đã hoàn thiện

- **Header responsive:** Thanh thông báo freeship, logo, ô tìm kiếm, Hotline / Tài khoản / Giỏ hàng, menu ngang có hiệu ứng gạch chân animation trên desktop và **Slide-in Drawer** mượt mà trên mobile/tablet.
- **Hero Banner:** Banner quảng bá bo góc responsive.
- **Voucher / Listbank:** 5 thẻ mã giảm giá thiết kế dạng vé khuyết 2 bên, hỗ trợ bấm **Lưu lại** để copy mã nhanh vào clipboard.
- **Danh sách sản phẩm:** Hiển thị lưới sản phẩm *Mật ong nhập khẩu* với tag *Bán chạy*, giá bán, giá gốc gạch ngang và nút thêm giỏ hàng.
- **Footer:** Thiết kế 4 cột (Giới thiệu, Thông tin liên hệ, Liên kết nhanh, Chính sách), form đăng ký nhận tin và liên kết mạng xã hội.

---

## Hướng dẫn chạy dự án

1. **Yêu cầu:** Cài đặt [.NET 10 SDK](https://dotnet.microsoft.com/download).
2. **Clone repository:**
   ```bash
   git clone https://github.com/ngocquydev/web-ban-mat-ong.git
   cd web-ban-mat-ong
   ```
3. **Khôi phục package và chạy dự án:**
   ```bash
   dotnet restore
   dotnet watch
   ```
   *(Hoặc dùng `dotnet run` nếu không cần tự động reload khi sửa file).*
4. Mở trình duyệt theo địa chỉ hiển thị trong terminal (ví dụ `http://localhost:5xxx`).

