<p align="center">
  <a href="https://proxy.monster/mcp"><img src="assets/banner.png" alt="proxy.monster MCP server: your agent handles the code, we handle the IPs" width="100%"></a>
</p>

<h1 align="center">proxy.monster MCP Server</h1>

<p align="center">
  <b>Buy, generate and manage residential, ISP, datacenter and IPv6 proxies from Claude, ChatGPT, Cursor or any MCP client.</b><br>
  Remote server · Streamable HTTP · OAuth or API key · No KYC
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=io.github.proxy-monster/proxy-monster"><img src="https://img.shields.io/badge/MCP_Registry-io.github.proxy--monster%2Fproxy--monster-0a0a0a?style=flat-square" alt="Official MCP Registry"></a>
  <a href="https://glama.ai/mcp/connectors/io.github.proxy-monster/proxy-monster"><img src="https://img.shields.io/badge/Glama-connector-ffd400?style=flat-square" alt="Glama connector"></a>
  <img src="https://img.shields.io/badge/transport-Streamable_HTTP-0a0a0a?style=flat-square" alt="Streamable HTTP">
  <img src="https://img.shields.io/badge/auth-OAuth_%7C_API_key-0a0a0a?style=flat-square" alt="OAuth or API key">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-ffd400?style=flat-square" alt="MIT license"></a>
  <a href="https://www.tensorblock.co/mcp/servers/github-proxy-monster-mcp-099e0370"><img src="https://mcp-index.tensorblock.co/v1/servers/github-proxy-monster-mcp-099e0370/badge.svg" alt="Indexed on TensorBlock MCP Index" /></a>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=proxy-monster&config=eyJ1cmwiOiJodHRwczovL21jcC5wcm94eS5tb25zdGVyL21jcCJ9"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add to Cursor" height="32"></a>
  <a href="https://vscode.dev/redirect/mcp/install?name=proxy-monster&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//mcp.proxy.monster/mcp%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_server-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Install in VS Code" height="32"></a>
</p>

<p align="center">
  <a href="https://proxy.monster">Website</a> ·
  <a href="https://proxy.monster/mcp">MCP docs</a> ·
  <a href="https://proxy.monster/pricing/">Pricing</a> ·
  <a href="#connect">Connect</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#faq">FAQ</a>
</p>

---

**proxy.monster** is a no-KYC proxy provider. This MCP server lets an AI agent work with your proxy.monster account in plain words: check your balance, compare prices, generate ready-to-paste proxy lists, write the scraping code that uses them, and buy or renew proxies **only if you allow spending**.

> "Give me 20 sticky residential proxies in Germany, SOCKS5, and a Python script that uses them."

It is a **remote MCP server**: there is nothing to install, build or host.

| | |
|---|---|
| Endpoint | `https://mcp.proxy.monster/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth (sign in with your proxy.monster account) or an API key as `Authorization: Bearer` |
| Clients | Claude, Claude Code, ChatGPT, Cursor, VS Code, Windsurf, Cline and any MCP client |
| Docs | <https://proxy.monster/mcp> |

## Contents

- [Proxies you can manage](#proxies-you-can-manage)
- [Connect](#connect)
- [Tools](#tools)
- [Spending is off by default](#spending-is-off-by-default)
- [Use cases and example prompts](#use-cases-and-example-prompts)
- [FAQ](#faq)
- [Support](#support)

## Proxies you can manage

| Proxy type | What it is | Price from |
|---|---|---|
| [Residential proxies](https://proxy.monster/residential-proxies/) | 40M+ home IPs in 195 countries, rotating or sticky, country / state / city targeting | $1.50 / GB |
| [Static residential (ISP) proxies](https://proxy.monster/isp-proxies/) | The same home-grade IP all month, HTTP(S) and SOCKS5, UDP over SOCKS5 | $2.00 / IP |
| [Dedicated datacenter proxies](https://proxy.monster/dedicated-datacenter-proxies/) | Private IPv4 on 10 Gbps+ nodes | $1.50 / IP |
| [Rotating datacenter proxies](https://proxy.monster/rotating-datacenter-proxies/) | 15,000 IPs, unlimited traffic | $6.99 / day |
| [Rotating IPv6 proxies](https://proxy.monster/ipv6-proxies/) | Billed by the thread, not the GB | $0.20 / thread |

Every pool works over **HTTP(S) and [SOCKS5](https://proxy.monster/socks5-proxies/)** with the same credentials. Sign-up is an e-mail address and a password: **no ID, no selfie, no KYC**. Pay with Bitcoin, Monero, USDT and other coins, or by card. See [all prices](https://proxy.monster/pricing/).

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

### Cursor

Click **Add to Cursor** above, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "proxy-monster": {
      "url": "https://mcp.proxy.monster/mcp"
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/proxy-monster/mcp
```

The extension ([`gemini-extension.json`](gemini-extension.json)) adds the server with sign-in. Codex, Claude Desktop (config file) and VS Code: see the ready-to-copy files in [`examples/`](examples/).

### VS Code, Windsurf, Cline and other clients

Use the same `url`. Clients that do not support OAuth can send an API key:

```json
{
  "mcpServers": {
    "proxy-monster": {
      "url": "https://mcp.proxy.monster/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Tools

| Tool | What it does | Spends money |
|---|---|---|
| `get_account` | E-mail, balance, and whether this connection may spend | no |
| `list_products` | Products with public prices, volume tiers, durations and countries | no |
| `get_quote` | Exact price of a new order or of a renewal, with tiers, reseller discount and promo code. When payments are allowed, a `quote_id` valid 10 minutes | no |
| `list_locations` | Countries, targeting (country / state / city), session types and protocols | no |
| `list_services` | Your proxy services with status, expiry and traffic left | no |
| `get_service` | Connection details of one service: host, ports, username, password, allowed IPs | no |
| `get_usage` | Traffic used per service; GB bought, used and left for residential | no |
| `generate_proxies` | Ready-to-paste proxy lines, with targeting and rotating or sticky sessions | no |
| `get_code_sample` | cURL, Python and Node.js snippets that send a request through a proxy | no |
| `create_topup_link` | Link to the add-funds page, where you pay by card or crypto yourself | no |
| `create_order` | Buys what a quote describes, at its exact price, from your balance | **yes** |
| `renew_service` | Renews a proxy from a renewal quote, at its exact price, from your balance | **yes** |

## Spending is off by default

- A new connection can read your account but **cannot buy anything**. You allow spending for that connection when you sign in or later in the dashboard; for an API key, spending is a permission you give the key.
- Allowing it asks you to **confirm it is you** (password, plus your two-step code if you use one, or a code by e-mail when your account has neither) and to **choose your limits**: a maximum per order and per 24 hours, or no limit. We send you an e-mail.
- Buying takes two steps: `get_quote` gives a price and a `quote_id`, then `create_order` or `renew_service` buys with it. A quote is valid 10 minutes, for one purchase, at exactly that price. If the price moved, or the purchase is above your limit, nothing is bought.
- `create_order` and `renew_service` only pay from your **account balance**, never from a card. Your agent has to show you the configuration and the total and get an explicit yes before it calls them.
- Every purchase carries an idempotency key, so a retried call never buys twice.
- Adding funds always happens on our website, by you: the agent can only give you the link.

## Use cases and example prompts

| Use case | Ask your agent |
|---|---|
| [Web scraping](https://proxy.monster/web-scraping-proxies/) | "Write a Python script that scrapes this page through my residential proxy, with a new IP on every request." |
| SERP and price monitoring | "Give me 50 rotating residential proxies in the US, state-level targeting, HTTP." |
| Multi-account and antidetect browsers | "Give me 20 sticky residential proxies in Germany, SOCKS5, 30-minute sessions." |
| Static IPs for long sessions | "What would 5 static ISP proxies in the US cost for 3 months?" |
| Account housekeeping | "How much residential traffic do I have left?" · "Renew my datacenter proxies for another month." |

More example conversations for Claude, ChatGPT, Cursor and Claude Code: [`examples/README.md`](examples/README.md).

## FAQ

**What is the proxy.monster MCP server?**
A remote [Model Context Protocol](https://modelcontextprotocol.io) server that connects AI assistants such as Claude, ChatGPT and Cursor to a proxy.monster account, so they can list products, price a configuration, generate proxy lists and code, and manage proxy services.

**Do I need to install anything?**
No. The server runs at `https://mcp.proxy.monster/mcp`. You add the URL to your MCP client and sign in.

**Can my agent spend my money?**
Only if you allow it. Spending is off for every new connection, purchases only use your account balance, and adding funds is always done by you on the website.

**Do I need to verify my identity (KYC)?**
No. A proxy.monster account is an e-mail address and a password, for every product.

**Which protocols do the proxies support?**
HTTP, HTTPS and SOCKS5 on every pool. Static ISP proxies also carry UDP over SOCKS5.

**Is there an API besides MCP?**
Yes, a REST API with the same features. Create an API key in your dashboard, under **Developers**.

## More from proxy.monster

- [proxy-monster/docs](https://github.com/proxy-monster/docs): REST API, OpenAPI, proxy connection guides and code examples ([Discussions](https://github.com/proxy-monster/docs/discussions))
- [proxy-monster/proxy-data](https://github.com/proxy-monster/proxy-data): open data on proxy providers, KYC Index and crypto payment matrix (CC BY 4.0)
- [proxy-monster/free-proxy-list](https://github.com/proxy-monster/free-proxy-list): free HTTP, HTTPS, SOCKS4 and SOCKS5 proxies, tested every few minutes

## Support

- Website: <https://proxy.monster>
- MCP docs: <https://proxy.monster/mcp>
- E-mail: contact@proxy.monster

This repository holds the documentation and the [`server.json`](server.json) entry for MCP registries (`io.github.proxy-monster/proxy-monster`). The server itself runs on proxy.monster's infrastructure.
