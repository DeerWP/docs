# Webhook

DeerWP gửi một lượt HTTP POST kèm thân JSON khi dữ liệu cửa hàng thay đổi. Mã nhận mẫu chạy được: [webhook-receiver](https://github.com/DeerWP/webhook-receiver).

## Header

| Header | Giá trị |
| --- | --- |
| `X-DeerWP-Event` | Tên sự kiện |
| `X-DeerWP-Delivery-Id` | Mã lượt gửi, giữ nguyên ở các lần gửi lại |
| `X-DeerWP-Attempt` | Lần gửi thứ mấy |
| `X-DeerWP-Timestamp` | Unix time, tính bằng giây |
| `X-DeerWP-Signature` | `sha256=` kèm HMAC dạng hex |
| `X-DeerWP-Site`, `X-DeerWP-Site-Id` | Cửa hàng gửi tin |

## Kiểm chữ ký

```text
signature = "sha256=" + hex(HMAC_SHA256(secret, timestamp + "." + raw_body))
```

Dùng thân thô của request. Đọc JSON rồi ghi lại có thể làm thân đổi và chữ ký lệch. Từ chối timestamp lệch quá 5 phút so với đồng hồ của bạn, và so chữ ký bằng hàm thời gian hằng (constant time).

## Hai kiểu thân

**Thay đổi nội dung** có `schema_version` và mảng `changes`. Mỗi phần tử gồm `object_type`, `event`, `label`, `before`, `after`, `changed_keys`. Các sự kiện: `created`, `updated`, `published`, `unpublished`, `deleted`, `restored`, `purged`, `imported`. Ô `event` ngoài cùng của thân luôn là `batch`, kể cả khi chỉ có một thay đổi, nên hãy đọc tên sự kiện ở từng phần tử hoặc ở header.

**Sự kiện nghiệp vụ** có `"schema": "deerwp.event/1"`:

```json
{
  "schema": "deerwp.event/1",
  "event": "order.placed",
  "event_id": "...",
  "occurred_at": "2026-12-26T03:00:00.000Z",
  "site": { "id": "...", "code": "...", "url": "...", "name": "...", "environment": "...", "platform": "medusa" },
  "origin": { "source": "storefront", "webhook_id": null },
  "data": {}
}
```

| Nhóm | Sự kiện |
| --- | --- |
| Đơn hàng | `order.placed`, `order.paid`, `order.fulfillment_updated`, `order.completed`, `order.canceled` |
| Lead | `lead.created` |
| Khách hàng | `customer.created`, `customer.updated` |
| Đánh giá | `review.submitted` |
| Giá và tồn kho | `price.updated`, `inventory.updated` |
| Tin nhận vào | `inbound.received` |

`customer.updated`, `price.updated`, `inventory.updated` được gom, tối đa 200 bản ghi trong `data.items`. Sự kiện có dữ liệu khách hàng bắt buộc địa chỉ nhận là `https://`.

Nút **Gửi thử** trong admin gửi sự kiện `test`.

## Gửi lại

Trả mã 2xx trong vòng 10 giây. DeerWP gửi lại sau 1, 5, 30 phút khi lỗi mạng, mã 5xx, hoặc 408, 425, 429. Chuyển hướng và các mã 4xx khác không được gửi lại. Dùng mã lượt gửi để bỏ tin trùng. Admin giữ nhật ký gửi 90 ngày và gửi lại được từ đó.
