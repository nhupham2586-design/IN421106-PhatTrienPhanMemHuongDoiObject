# ShopOnline — Bài tập Ch01 (IN4211)

Web bán hàng hoa tươi viết bằng C# / .NET 10, mở và chạy được trong **Visual Studio 2022/2026**.
Đây là bài tập cuối của Chương 1 (Phân tích yêu cầu & Domain Modeling) được chuyển đề sang **web bán hàng** theo yêu cầu.

> Nguồn đề: `IN4211-ch01-gioi-thieu.pdf` — Bài tập Ch01, 100 điểm (User Stories 20 · Sơ đồ lớp 15 · Domain classes 35 · Demo 20 · Git/PR 10).

## Cấu trúc

```
ShopOnline.slnx
├── docs/
│   ├── 01-user-stories.md        # 8 story, 3 vai trò, mỗi story ≥ 2 AC
│   └── 02-class-diagram.md       # Mermaid class diagram + vòng đời đơn hàng
└── src/
    ├── ShopOnline.Domain/        # thư viện class: 5 entity + enum
    │   └── Entities/
    │       ├── Customer.cs
    │       ├── Product.cs
    │       ├── Cart.cs           # Cart + CartItem
    │       ├── Order.cs          # Order + OrderStatus
    │       └── OrderItem.cs
    └── ShopOnline.Web/           # ASP.NET Core Razor Pages
        ├── Pages/                # Index, Cart, Checkout, OrderDetails, Orders
        ├── Services/ShopService.cs
        └── wwwroot/
```

## Mở trong Visual Studio

1. Mở Visual Studio → **Open a project or solution** → chọn `ShopOnline.slnx`.
2. Chọn project `ShopOnline.Web` làm startup project → nhấn **F5** (IIS Express hoặc Kestrel).
3. Trình duyệt mở `https://localhost:<port>/`.
4. Thay vì Visual Studio có thể chạy: `dotnet run --project src/ShopOnline.Web`.

> Ch01 chỉ dùng dữ liệu in-memory (`ShopService`), chưa cần PostgreSQL/EF Core — đúng phạm vi chương này.

## Luồng demo (7 bước)

1. Trang chủ `/Index` — xem 5 sản phẩm, giá và tồn kho.
2. Bấm **Thêm vào giỏ** ở một sản phẩm.
3. Vào `/Cart` — kiểm tra số lượng, tổng tiền; thử xoá một dòng.
4. Vào `/Checkout` — điền họ tên, email, điện thoại.
5. Bấm **Xác nhận đặt hàng** — xem chi tiết đơn `/OrderDetails`.
6. Vào `/Orders` (nhân viên) — xác nhận thanh toán → giao hàng → hoàn tất.
7. Thử vi phạm luật: huỷ đơn đã `Completed` hoặc thêm hàng vượt tồn → hệ thống từ chối và báo lỗi.

Kiểm tra nhanh bằng lệnh (không cần trình duyệt):

```powershell
dotnet build ShopOnline.slnx
dotnet run --project src/ShopOnline.Web
```

## Nộp bài (Git / Pull Request)

```bash
git clone https://github.com/nhupham2586-design/IN421106-PhatTrienPhanMemHuongDoiObject.git
cd IN421106-PhatTrienPhanMemHuongDoiObject
git switch -c ch01/web-ban-hang
git add .
git commit -m "feat(...): ..."
git push -u origin ch01/web-ban-hang
```

Sau đó mở Pull Request `ch01/web-ban-hang → main`, tag giảng viên, mô tả:

- **What:** Bài tập Ch01 chuyển đề sang web bán hàng ShopOnline: 8 user story, sơ đồ lớp Mermaid, 5 entity OOP và web Razor Pages chạy đủ luồng đặt hàng.
- **Why:** Hoàn thành HĐ1.3 — phân tích yêu cầu và domain modeling (CLO1, CLO4, CLO5).
- **How to test:** Mở `ShopOnline.slnx` trong Visual Studio, F5 project `ShopOnline.Web`, làm theo 7 bước demo ở trên; `dotnet build` không lỗi.

## Quy ước commit (Conventional Commits)

`type(scope): subject` — ví dụ: `feat(domain): add Product entity with stock validation`.
Các type: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`. Subject viết ngắn bằng tiếng Anh.
