# MCP server

Each DeerWP store can run its own [Model Context Protocol](https://modelcontextprotocol.io) server. An assistant connected to it can search, read and edit the store through the same admin API that staff use, with the permissions of the person who signed in.

## Connect

You need the MCP server address of your store, shown in the admin under **Settings > API Key & MCP**. The examples use `https://mcp.example.com/mcp`.

**Claude or ChatGPT:** add the address as a custom connector. Whether your plan allows this depends on the provider.

**Claude Code:**

```bash
claude mcp add --transport http deerwp https://mcp.example.com/mcp
```

**Cursor** (`.cursor/mcp.json`):

```json
{ "mcpServers": { "deerwp": { "url": "https://mcp.example.com/mcp" } } }
```

The assistant opens your store's sign-in page. You enter your admin email and password there, not in the chat, and then allow the connection.

**Automation such as n8n:** create an MCP key in the same settings screen and send it as `Authorization: Bearer <key>`. The key acts as the person who created it.

## Tools

| Task | Tools |
| --- | --- |
| Find and read | `deerwp_search`, `deerwp_get`, `deerwp_get_specs`, `deerwp_read` |
| Learn how to do a task | `deerwp_guide` (playbooks), `deerwp_describe` (request schema) |
| Text, SEO, FAQ | `deerwp_edit_content`, `deerwp_replace_text`, `deerwp_edit_seo`, `deerwp_edit_faq` |
| Prices and specifications | `deerwp_edit_price`, `deerwp_edit_spec` |
| Pages and blocks | `deerwp_block_catalog`, `deerwp_page_blocks`, `deerwp_create_page`, `deerwp_edit_layout`, `deerwp_edit_block`, `deerwp_publish_page`, `deerwp_layout_history` |
| Images | `deerwp_add_images`, `deerwp_media_view`, `deerwp_media_move`, `deerwp_edit_media_alt` |
| Many records | `deerwp_bulk` (up to 500 products), `deerwp_write_batch` |
| Other admin tasks | `deerwp_write` |
| Undo | `deerwp_undo` |

The list depends on the installed version. Your client shows the exact set after connecting.

## Approval

The store operator chooses how edits are approved:

| Mode | What happens |
| --- | --- |
| Approval page (default) | The assistant gets a before-and-after view and a link. The edit is saved after a signed-in person clicks Approve. |
| Approval in chat | You confirm in the conversation with a one-time code. This is weaker, because the assistant passes the code along. |
| No approval | Edits are saved on the first call. |

A separate option, off by default, lets low-risk edits such as text, SEO and image alt text save directly. Those edits can be undone for 7 days. Draft pages are also saved without asking, because visitors cannot see them.

Keep the approval page on if the assistant reads content written by other people, such as reviews or form submissions. That text can contain instructions aimed at the assistant.

## Limits in every mode

- The assistant can only do what the signed-in user's role allows.
- Staff accounts, invitations, API keys, MCP keys and permissions cannot be changed through MCP, even by a super admin.
- If someone else changed a record after the assistant read it, the edit stops.
- Connections can be revoked in the admin. Changing your password does not revoke them.
- Accounts with two-factor authentication cannot sign in through the MCP server yet.
