# Store API

Mỗi cửa hàng DeerWP mở một API công khai trên chính domain của shop, dưới đường dẫn `/store`. Dùng nó để hiện sản phẩm trong app hoặc kênh bán khác. Mã mẫu Next.js: [storefront-starter](https://github.com/DeerWP/storefront-starter).

## Xác thực

Mọi request cần publishable key của cửa hàng, tạo trong admin:

```bash
curl https://shop.example.com/store/regions \
  -H "x-publishable-api-key: pk_..."
```

Thiếu khoá thì API trả mã 400. Publishable key chỉ nhận diện kênh bán, không phải bí mật. Đừng bao giờ đặt admin API key hay khoá MCP vào trang bán hàng.

## Route của Medusa

DeerWP v4.32.0 chạy trên Medusa v2, nên các route chuẩn về sản phẩm, khu vực, giỏ hàng, đơn hàng theo [tài liệu Store API của Medusa](https://docs.medusajs.com/api/store). Muốn lấy giá thì truyền region:

```text
GET /store/products?region_id=reg_...&fields=*variants.calculated_price
```

## Route của DeerWP

| Route | Trả về |
| --- | --- |
| `GET /store/product-list` | Sản phẩm, có lọc và sắp theo giá |
| `GET /store/search/suggest?q=` | Gợi ý tìm kiếm |
| `GET /store/flash-sale` | Flash sale đang chạy và sắp bắt đầu trong 48 giờ |
| `GET /store/product-reviews?product_id=` | Đánh giá đã duyệt của một sản phẩm |
| `GET /store/product-reviews/summary?product_id[]=` | Điểm đánh giá tổng hợp, tối đa 60 sản phẩm |

Các route này có giới hạn tần suất. Nên cache kết quả ở máy chủ của bạn.
