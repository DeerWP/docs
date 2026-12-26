# Cổng MCP

Mỗi cửa hàng DeerWP chạy được một cổng [Model Context Protocol](https://modelcontextprotocol.io) riêng. Trợ lý AI nối vào cổng thì tìm, đọc, sửa cửa hàng qua đúng API mà nhân viên dùng trong admin, với quyền của người đã đăng nhập.

## Kết nối

Bạn cần địa chỉ cổng MCP của cửa hàng, xem ở **Cài đặt > API Key & MCP** trong admin. Ví dụ dưới đây dùng `https://mcp.example.com/mcp`.

**Claude hoặc ChatGPT:** thêm địa chỉ này làm kết nối tuỳ chỉnh. Gói nào có mục này do nhà cung cấp AI quyết.

**Claude Code:**

```bash
claude mcp add --transport http deerwp https://mcp.example.com/mcp
```

**Cursor** (`.cursor/mcp.json`):

```json
{ "mcpServers": { "deerwp": { "url": "https://mcp.example.com/mcp" } } }
```

Trợ lý mở trang đăng nhập của chính cửa hàng. Bạn nhập email và mật khẩu admin ở đó, không nhập trong khung chat, rồi đồng ý kết nối.

**Tác vụ tự động như n8n:** tạo khoá MCP ở cùng màn cài đặt, gửi kèm header `Authorization: Bearer <khoá>`. Khoá hành động bằng tên người tạo ra nó.

## Công cụ

| Việc | Công cụ |
| --- | --- |
| Tìm và đọc | `deerwp_search`, `deerwp_get`, `deerwp_get_specs`, `deerwp_read` |
| Xem cách làm một việc | `deerwp_guide` (playbook), `deerwp_describe` (khuôn dữ liệu) |
| Chữ, SEO, hỏi đáp | `deerwp_edit_content`, `deerwp_replace_text`, `deerwp_edit_seo`, `deerwp_edit_faq` |
| Giá và thông số | `deerwp_edit_price`, `deerwp_edit_spec` |
| Trang và block | `deerwp_block_catalog`, `deerwp_page_blocks`, `deerwp_create_page`, `deerwp_edit_layout`, `deerwp_edit_block`, `deerwp_publish_page`, `deerwp_layout_history` |
| Ảnh | `deerwp_add_images`, `deerwp_media_view`, `deerwp_media_move`, `deerwp_edit_media_alt` |
| Nhiều bản ghi | `deerwp_bulk` (tối đa 500 sản phẩm), `deerwp_write_batch` |
| Việc quản trị khác | `deerwp_write` |
| Hoàn tác | `deerwp_undo` |

Danh sách tuỳ phiên bản đang cài. Trợ lý hiện đúng bộ công cụ sau khi kết nối.

## Duyệt thay đổi

Người vận hành cửa hàng chọn một trong ba cách:

| Cách | Điều xảy ra |
| --- | --- |
| Trang duyệt (mặc định) | Trợ lý nhận bản trước và sau kèm một link. Người đang đăng nhập bấm Duyệt thì thay đổi mới được lưu. |
| Duyệt qua chat | Bạn xác nhận trong cuộc trò chuyện bằng mã dùng một lần. Cách này yếu hơn vì trợ lý là bên chuyển mã. |
| Không duyệt | Thay đổi được lưu ngay ở lượt gọi đầu. |

Có một công tắc riêng, mặc định tắt, cho phép lưu thẳng các sửa đổi ít rủi ro như chữ, SEO, alt ảnh. Những sửa đổi này hoàn tác được trong 7 ngày. Trang nháp cũng được lưu không cần hỏi, vì khách chưa nhìn thấy.

Nên giữ trang duyệt nếu trợ lý phải đọc nội dung do người khác viết, như đánh giá hay form khách gửi. Trong đó có thể có câu lệnh nhắm vào trợ lý.

## Giới hạn ở mọi cách duyệt

- Trợ lý chỉ làm được những gì role của người đăng nhập cho phép.
- Tài khoản nhân viên, lời mời, API key, khoá MCP và phân quyền không sửa được qua MCP, kể cả với tài khoản quyền cao nhất.
- Bản ghi bị người khác sửa sau lúc trợ lý đọc thì lượt ghi dừng lại.
- Thu hồi kết nối trong admin. Đổi mật khẩu không tự cắt kết nối.
- Tài khoản bật xác thực hai lớp chưa đăng nhập được qua cổng MCP.
