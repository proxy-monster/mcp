<p align="center"><img src="logo.png" width="96" alt="proxy.monster"></p>

# proxy.monster MCP server

Buy and manage proxies from Claude, ChatGPT, Cursor or any MCP client. Your agent checks your balance, prices a configuration, generates proxy lines and connection code, and buys or renews proxies only if you allow spending.

[proxy.monster](https://proxy.monster) sells residential, static ISP, datacenter, rotating datacenter, rotating IPv6 and unlimited residential proxies in 195 countries, over HTTP(S) and SOCKS5. Sign-up is an e-mail address and a password: no ID, no selfie, no KYC.

This is a **remote server**: there is nothing to install or run.

| | |
|---|---|
| Endpoint | `https://mcp.proxy.monster/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth (sign in with your proxy.monster account) or an API key as `Authorization: Bearer` |
| Docs | <https://proxy.monster/mcp> |

## Connect

### Claude (claude.ai and desktop)

Settings → Connectors → **Add custom connector**, paste `https://mcp.proxy.monster/mcp`, then sign in with your proxy.monster account.

### Claude Code

```bash
claude mcp add --transport http proxy-monster https://mcp.proxy.monster/mcp
```

Then type `/mcp` in Claude Code, pick `proxy-monster` and sign in. To use an API key instead (create one in your dashboard, under **Developers**):

```bash
claude mcp add --transport http proxy-monster https://mcp.proxy.monster/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### ChatGPT

Add a custom MCP server (connector), paste `https://mcp.proxy.monster/mcp` as its URL, choose **OAuth**, and sign in when ChatGPT asks.

### Cursor, VS Code and other clients

```json
{
  "mcpServers": {
    "proxy-monster": {
      "url": "https://mcp.proxy.monster/mcp"
    }
  }
}
```

Clients that do not support OAuth can send an API key with `"headers": { "Authorization": "Bearer YOUR_API_KEY" }`.

## Tools

| Tool | What it does | Spends money |
|---|---|---|
| `get_account` | E-mail, balance, and whether this connection may spend | no |
| `list_products` | Products with public prices, volume tiers, durations and countries | no |
| `get_quote` | Exact price of a configuration, with tiers, reseller discount and promo code | no |
| `list_locations` | Countries, targeting (country / state / city), session types and protocols | no |
| `list_services` | Your proxy services with status, expiry and traffic left | no |
| `get_service` | Connection details of one service: host, ports, username, password, allowed IPs | no |
| `get_usage` | Traffic used per service; GB bought, used and left for residential | no |
| `generate_proxies` | Ready-to-paste proxy lines, with targeting and rotating or sticky sessions | no |
| `get_code_sample` | cURL, Python and Node.js snippets that send a request through a proxy | no |
| `create_topup_link` | Link to the add-funds page, where you pay by card or crypto yourself | no |
| `create_order` | Buys proxies and pays from your balance | **yes** |
| `renew_service` | Renews a proxy and pays from your balance | **yes** |

## Spending is off by default

- A new connection can read your account but **cannot buy anything**. You allow spending for that connection when you sign in; for an API key, spending is a permission you give the key.
- `create_order` and `renew_service` only pay from your **account balance**, never from a card. Your agent has to show you the configuration and the total and get an explicit yes before it calls them.
- Every purchase carries an idempotency key, so a retried call never buys twice.
- Adding funds always happens on our website, by you: the agent can only give you the link.

## Example prompts

- "How much residential traffic do I have left?"
- "Give me 20 sticky residential proxies in Germany, SOCKS5."
- "What would 5 static ISP proxies in the US cost for 3 months?"
- "Write a Python script that scrapes this page through my proxy."
- "Renew my datacenter proxies for another month."

## Support

- Website: <https://proxy.monster>
- E-mail: contact@proxy.monster

This repository holds the documentation and the [`server.json`](server.json) entry for MCP registries. The server itself runs on proxy.monster's infrastructure.
