# Examples

Ready-to-copy client configurations for the proxy.monster MCP server (`https://mcp.proxy.monster/mcp`) and example conversations.

| File | Client | Where it goes |
|---|---|---|
| [`claude_desktop_config.json`](claude_desktop_config.json) | Claude Desktop (config file, via `mcp-remote`) | `~/Library/Application Support/Claude/` (macOS) or `%APPDATA%\Claude\` (Windows) |
| [`cursor-mcp.json`](cursor-mcp.json) | Cursor | `~/.cursor/mcp.json` or `.cursor/mcp.json` |
| [`vscode-mcp.json`](vscode-mcp.json) | VS Code (Copilot agent mode) | `.vscode/mcp.json` |
| [`codex-config.toml`](codex-config.toml) | OpenAI Codex CLI | `~/.codex/config.toml` |
| [`gemini-settings.json`](gemini-settings.json) | Gemini CLI | `~/.gemini/settings.json` (or `gemini extensions install https://github.com/proxy-monster/mcp`) |

Claude (web and desktop) and ChatGPT need no file: add a custom connector with the URL above and sign in. Replace `YOUR_API_KEY` with a key from your [dashboard](https://dashboard.proxy.monster) (**Developers**), or leave the header out in clients that support OAuth sign-in. Never commit a real key.

## Example conversations

### Claude: price check before buying

> **You:** What would 5 static ISP proxies in the US cost for 3 months?
>
> **Claude** calls `get_quote` (`product: isp, quantity: 5, months: 3, country: US`) and answers with the total, the price per proxy and any volume tier. Nothing is bought.

### ChatGPT: proxies and the code that uses them

> **You:** Give me 20 sticky residential proxies in Germany, SOCKS5, 30-minute sessions, and a Python script that checks each one.
>
> **ChatGPT** calls `list_services` to find your residential service, then `generate_proxies` (`country: DE, protocol: socks5, session: sticky, session_minutes: 30, count: 20`) and `get_code_sample` (`language: python`), and returns the list and a script built on it. The lines contain your password: keep them out of shared chats and repositories.

### Cursor: scraping with rotation

> **You:** Add a proxy to this Scrapy project, new IP on every request, US only.
>
> **Cursor** calls `list_services` to find your residential service, `get_service` for the host, port and credentials, and edits `settings.py` with a rotating `country-US` username. Credentials stay in environment variables.

### Claude Code: account housekeeping

> **You:** How much residential traffic do I have left, and when do my datacenter proxies expire?
>
> **Claude Code** calls `get_usage` and `list_services` and summarises GB left and expiry dates. If you then say "renew them for a month", it calls `renew_service` only when spending is allowed for this connection, after showing you the total.
