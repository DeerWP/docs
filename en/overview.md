# What is DeerWP?

DeerWP is a platform for running an online store on your own server. One installation contains the storefront, a drag-and-drop page builder, the store admin, promotions, a blog, lead forms, SEO tools and an MCP server for AI assistants.

## How it is built

| Part | Technology |
| --- | --- |
| Storefront | Next.js, React |
| Page builder | Puck |
| Commerce, content and accounts | Medusa v2 |
| Database and cache | PostgreSQL, Redis |
| Packaging | Docker |

Product, order and customer data is stored in the PostgreSQL database on the store owner's server.

Despite the name, DeerWP is not a WordPress plugin or theme. It does not run WordPress plugins.

## Who it fits

- Stores that need flash sales, gifts, bundles, installment plans or product comparison without assembling plugins.
- Owners who want to pay once and keep the store and its data on a server they rent.
- Teams that want an AI assistant to edit products, prices, SEO and page layouts with limited permissions.

## When to choose something else

- You depend on a plugin that only exists for WordPress.
- You do not want to rent a server. A hosted SaaS platform includes hosting in its price.
- Your developers need to write and own all the source code. The DeerWP core is proprietary.

There is a fuller comparison with WordPress, SaaS platforms and custom development at [deerwp.com/en/compare](https://www.deerwp.com/en/compare).

## Try it

- [Admin demo](https://admin-demo.deerwp.com/app/login?demo-user=true): signs you in automatically. Edits are real, and the shop resets every hour. During a reset it is unavailable for about two minutes.
- [Page builder demo](https://demo.deerwp.com/edit)
- [Themes, each with its own demo store](https://www.deerwp.com/en/themes)
