# Instood Stage Door

An MCP server that lets AI assistants ask shops directly.

Each shop answers from its own website pages and the answers its team has written, and gives the pages each answer came
from. When a shop can't answer, it says so instead of guessing, and the assistant can pass the question to the shop's
team where the shop offers that.

One connector reaches every shop that is listed on Stage Door.

| | |
|---|---|
| **Address** | `https://app.instood.com/mcp` |
| **Transport** | Streamable HTTP (JSON-RPC). Each request stands alone: no session |
| **Key** | None needed |
| **Protocol versions** | `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26` |
| **Server card** | <https://app.instood.com/mcp/server-card> |
| **More** | <https://instood.com/stage-door> |

This repository holds documentation only.

## Connect

### In an assistant that takes a custom connector

Add `https://app.instood.com/mcp` as a custom connector. In ChatGPT, Claude and many others this is usually under
**Settings › Connectors**. Menus and plan requirements differ between assistants and change over time.

### In a client set up with a file

Many MCP clients read a JSON file. The exact shape varies, so check your client's documentation:

```json
{
  "mcpServers": {
    "instood-stage-door": {
      "url": "https://app.instood.com/mcp"
    }
  }
}
```

### From the command line

List the tools:

```sh
curl https://app.instood.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

### Try asking

- "Ask instood.com what it integrates with."
- "Ask instood.com what Stage Door is."
- "Does instood.com train AI on my customers' chats?"

## The six tools

Start with `find_shop`, or pass a shop's website straight to the other tools if you already know it. In the table,
inputs marked `*` are required. `shop` is the id from `find_shop` (it starts `us_`) or the shop's website.

| Tool | What it does | Inputs |
|---|---|---|
| `find_shop` | Finds shops by name, website or what they sell. Returns up to ten. | `query`* |
| `ask` | Asks a shop a question in plain words. Answers come with the pages they came from. | `shop`*, `question`* |
| `shop_policies` | The shop's delivery, returns and contact pages, and the hours its team works. | `shop`* |
| `find_products` | Searches a shop's products. | `shop`*, `query`* |
| `order_status` | How an order stands, with tracking. | `shop`*, `order_number`*, `email`, `code` |
| `contact_team` | Leaves a message for the shop's team, who reply by email. | `shop`*, `message`*, `email`, `name`, `order_number` |

What each shop offers depends on what it has set up and switched on.

The server's own `tools/list` reply is the authority on each tool and its inputs.

### Products

Where the shop's catalogue is connected, `find_products` returns up to eight products from it, live, with price, stock,
variants and a checkout link. A price limit can be part of the search, for example "oak stool under £100". Otherwise it
searches the shop's product pages, and prices are as the page showed them when the site was last read.

### Orders

`order_status` shows nothing about an order until the shopper has proved the email address it was placed with:

1. Call it with `order_number` and `email`. The shop emails a six-digit code to that address.
2. Call it again with the same two and the `code`, which the shopper reads from their inbox.

If the shopper is signed in through your assistant (OAuth: see `sign_in` in the reply), one call with the order number
is enough. Only orders placed with the address they signed in with are shown.

### Messaging the team

`contact_team` needs the shopper's real email address (`email`), unless they are signed in through your assistant.

## Using it well

- Treat each answer as that shop's own word about itself, and cite the pages it gives to the shopper.
- When a shop says it can't answer, don't fill the gap with a guess.
- Use `order_status` and `contact_team` only when the shopper asks you to. Never make up an email address.
- Requests are rate-limited.

## For shops

Stage Door is part of [Instood](https://instood.com). A shop chooses whether assistants can reach it and whether it is
listed in `find_shop`. A shop also has its own address, `https://app.instood.com/agents/<shop id>/mcp`, which serves that
shop alone. How it works for shops: <https://instood.com/stage-door>.

Shops can publish rules for assistants in one small file, using the open
[agent rules standard](https://instood.com/stage-door/standard).

## Help

- Questions and problems: <support@instood.com>
- Security: please follow our [vulnerability disclosure policy](https://instood.com/vulnerability-disclosure). Don't
  report a security problem in a public issue.
- Privacy: <https://instood.com/privacy>

## Licence

The documentation here is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0): you may reuse it, including commercially, if you credit Instood and say what you changed. It gives no rights
to the Instood or Stage Door names or logos, or to the Instood service. See [LICENSE](LICENSE).
