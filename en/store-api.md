# Store API

A DeerWP store exposes a public API on its own domain, under `/store`. Use it to show products in an app or another sales channel. A small Next.js example is in [storefront-starter](https://github.com/DeerWP/storefront-starter).

## Authentication

Every request needs the store's publishable key, created in the admin:

```bash
curl https://shop.example.com/store/regions \
  -H "x-publishable-api-key: pk_..."
```

Without the key the API replies with status 400. A publishable key identifies a sales channel and is not a secret. Never put an admin API key or an MCP key in a storefront.

## Medusa routes

DeerWP v4.32.0 runs on Medusa v2, so the standard Store routes for products, regions, carts and orders follow the [Medusa Store API reference](https://docs.medusajs.com/api/store). To read prices, pass a region:

```text
GET /store/products?region_id=reg_...&fields=*variants.calculated_price
```

## DeerWP routes

| Route | Returns |
| --- | --- |
| `GET /store/product-list` | Products with filters and price sorting |
| `GET /store/search/suggest?q=` | Search suggestions |
| `GET /store/flash-sale` | Running flash sales and those starting within 48 hours |
| `GET /store/product-reviews?product_id=` | Approved reviews of a product |
| `GET /store/product-reviews/summary?product_id[]=` | Rating summaries, up to 60 products |

These routes are rate-limited. Cache the responses on your server.
