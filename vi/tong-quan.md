# DeerWP là gì?

DeerWP là nền tảng website bán hàng chạy trên máy chủ của chính chủ shop. Một bản cài gồm trang bán hàng, Page Builder kéo-thả, admin, khuyến mãi, blog, form nhận lead, công cụ SEO và cổng MCP cho trợ lý AI.

## Cấu tạo

| Phần | Công nghệ |
| --- | --- |
| Trang bán hàng | Next.js, React |
| Page Builder | Puck |
| Bán hàng, nội dung, tài khoản | Medusa v2 |
| Cơ sở dữ liệu và cache | PostgreSQL, Redis |
| Đóng gói | Docker |

Dữ liệu sản phẩm, đơn hàng và khách hàng nằm trong PostgreSQL trên máy chủ của chủ shop.

Tên có chữ WP nhưng DeerWP không phải plugin hay theme WordPress, và không chạy được plugin WordPress.

## Hợp với ai

- Shop cần flash sale, quà tặng, combo, trả góp, so sánh sản phẩm mà không muốn ghép nhiều plugin.
- Chủ shop muốn trả tiền một lần, giữ website và dữ liệu trên máy chủ mình thuê.
- Đội muốn trợ lý AI sửa sản phẩm, giá, SEO, bố cục trang trong phạm vi quyền được cấp.

## Khi nào nên chọn cách khác

- Bạn cần một plugin chỉ có trên WordPress.
- Bạn không muốn thuê máy chủ. Nền tảng thuê bao đã gộp phần này vào giá.
- Đội dev cần tự viết và sở hữu toàn bộ mã nguồn. Lõi DeerWP là phần mềm độc quyền.

Bảng so sánh với WordPress, nền tảng thuê bao và thuê code riêng: [deerwp.com/compare](https://www.deerwp.com/compare).

## Dùng thử bản demo

- [Demo admin](https://admin-demo.deerwp.com/app/login?demo-user=true): tự đăng nhập, sửa và lưu thật. Mỗi giờ cửa hàng mẫu được nạp lại, lúc đó demo tạm ngưng khoảng hai phút.
- [Demo Page Builder](https://demo.deerwp.com/edit)
- [Kho theme, mỗi theme có một web demo](https://www.deerwp.com/themes)
