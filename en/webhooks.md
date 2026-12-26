# Webhooks

DeerWP sends an HTTP POST with a JSON body when store data changes. A working receiver is in [webhook-receiver](https://github.com/DeerWP/webhook-receiver).

## Headers

| Header | Value |
| --- | --- |
| `X-DeerWP-Event` | Event name |
| `X-DeerWP-Delivery-Id` | Delivery ID, the same on every retry |
| `X-DeerWP-Attempt` | Attempt number |
| `X-DeerWP-Timestamp` | Unix time in seconds |
| `X-DeerWP-Signature` | `sha256=` followed by a hex HMAC |
| `X-DeerWP-Site`, `X-DeerWP-Site-Id` | The store that sent it |

## Verify the signature

```text
signature = "sha256=" + hex(HMAC_SHA256(secret, timestamp + "." + raw_body))
```

Use the raw request body. Parsing and re-serializing the JSON can change it and break the signature. Reject timestamps more than 5 minutes from your clock, and compare signatures in constant time.

## Two kinds of body

**Content changes** carry `schema_version` and a `changes` array. Each change has `object_type`, `event`, `label`, `before`, `after` and `changed_keys`. The events are `created`, `updated`, `published`, `unpublished`, `deleted`, `restored`, `purged` and `imported`. The body's top-level `event` is always `batch`, even for one change, so read the event name from each change or from the header.

**Business events** carry `"schema": "deerwp.event/1"`:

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

| Group | Events |
| --- | --- |
| Orders | `order.placed`, `order.paid`, `order.fulfillment_updated`, `order.completed`, `order.canceled` |
| Leads | `lead.created` |
| Customers | `customer.created`, `customer.updated` |
| Reviews | `review.submitted` |
| Catalog | `price.updated`, `inventory.updated` |
| Inbound | `inbound.received` |

`customer.updated`, `price.updated` and `inventory.updated` are grouped, with up to 200 records in `data.items`. Events that carry customer data need an `https://` address.

The **Send test** button in the admin sends the event `test`.

## Retries

Reply with a 2xx status within 10 seconds. DeerWP retries after 1, 5 and 30 minutes on a network error, a 5xx status, or 408, 425 or 429. Redirects and other 4xx responses are not retried. Use the delivery ID to ignore duplicates. The admin keeps the delivery log for 90 days and can resend from it.
