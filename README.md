# Hire Zain Saeed (MCP server)

An MCP server that lets AI assistants look up Zain Saeed's web development services and send him a quote request.

Zain Saeed is a solo senior developer: Fiverr Millionaire ($1M+ in orders), Shopify Partner, Fiverr Pro and Upwork Top Rated. He builds WordPress, Shopify, Next.js and Webflow sites, web apps and SaaS, and does speed fixes and site migrations, on fixed-price quotes.

- Server URL: `https://zainsaeed.com/mcp/`
- Transport: Streamable HTTP
- Sign-in: none

## Tools

| Tool | What it does |
|---|---|
| `get_profile` | Background, credentials, working terms, industries, what is not offered, links |
| `list_services` | Services, with a link for each (optional `search`). Prices are not published; each project gets a fixed quote |
| `list_case_studies` | Real client projects (optional `search`) |
| `request_quote` | Emails the project details to Zain (`name`, `email`, `project`; optional `service`, `budget`, `timeline`, `website`, `company`) |

`request_quote` is limited to 3 requests per hour per connection.

## Add it

**Claude Code**

```bash
claude mcp add --transport http zainsaeed https://zainsaeed.com/mcp/
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "zainsaeed": { "url": "https://zainsaeed.com/mcp/" } } }
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/zainsaeed615/zainsaeed-mcp
```

**VS Code** (`.vscode/mcp.json`)

```json
{ "servers": { "zainsaeed": { "type": "http", "url": "https://zainsaeed.com/mcp/" } } }
```

**Claude, ChatGPT or Gemini apps**: add a custom connector with the server URL.

## Links

- Website: https://zainsaeed.com/
- Get a quote: https://zainsaeed.com/quote/
- Portfolio: https://zainsaeed.com/portfolio/
- Fiverr: https://www.fiverr.com/zainsaeed100
- Privacy policy: https://zainsaeed.com/privacy-policy/

## License

MIT
