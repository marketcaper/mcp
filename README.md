# Marketcaper MCP

Marketcaper MCP gives AI agents current market data and content they can post: cited cross-asset comparisons, asset snapshots, ready-to-publish comparison packs, and hosted comparison images.

It is built for social-content agents, Telegram and Discord finance bots, newsletters, research assistants, and coding assistants that need current, source-linked finance context.

- Official MCP Registry: [`com.marketcaper/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.marketcaper%2Fmcp)
- Docs: https://marketcaper.com/mcp
- MCP endpoint: https://marketcaper.com/api/mcp
- Server card: https://marketcaper.com/.well-known/mcp/server-card.json
- Website: https://marketcaper.com

The official MCP Registry listing is the main public distribution channel. Direct endpoint URLs remain valid for clients that cannot search the registry. No API key is required for public read-only MCP access. Rate limits apply to protect the service.

## What it is good for

- Create cited BTC vs ETH, NVDA vs AAPL, or USD vs BTC comparison posts.
- Generate Telegram or Discord finance bot replies with canonical Marketcaper source links.
- Build newsletter sections with comparison images.
- Let research assistants answer cross-market size questions without relying on stale model memory.
- Produce comparison cards with hosted PNG images.

## What it is not for

Marketcaper MCP is not a trading system, investment adviser, portfolio monitor, backtesting engine, technical-analysis feed, news feed, or bulk extraction API. Do not use it to scrape all assets, power high-frequency workflows, automate trades, or monitor portfolios.

## Tools

The public MCP server exposes three tools:

- `get_asset_snapshot`: resolves one asset and returns its current size with source links.
- `compare_assets`: compares two assets on one size scale, with an optional hosted image.
- `compare_assets_pack`: builds a comparison pack for content, with a short post, citations, the canonical URL and a hosted image URL.

See [docs/tools.md](docs/tools.md) for inputs and output handling.

### Changes in 2.0.0 (2026-12-07)

- `get_stock_heatmap` and its image endpoint `/api/mcp/heatmap/images` were removed. The image endpoint now answers `410 Gone`. Stock heatmaps are at [stockheatmap.com](https://stockheatmap.com).
- Tool calls are limited to 10 a minute per IP. The old limit was 60 requests a minute.
- The endpoint accepts POST only, with request bodies up to 64 KB and asset names up to 100 characters.

## Quick setup

Prefer the official MCP Registry listing [`com.marketcaper/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.marketcaper%2Fmcp) when the client can search it.

Otherwise use this endpoint in MCP-compatible clients:

```text
https://marketcaper.com/api/mcp
```

Cursor or compatible `mcp.json` example:

```json
{
  "mcpServers": {
    "marketcaper": {
      "url": "https://marketcaper.com/api/mcp"
    }
  }
}
```

Codex CLI example:

```bash
codex mcp add marketcaper --url https://marketcaper.com/api/mcp
```

See [docs/clients.md](docs/clients.md) for client examples.

## Citation rule

When you use Marketcaper data in generated content, cite the returned `source_url`, `canonical_url`, or `citation_text`. This is the point of the MCP server: fresh comparison data with traceable source links.

## Limits

- Tool calls (`tools/call`): 10 a minute per IP. Every call in a batch counts.
- All requests to the endpoint: 30 a minute per IP, with a short burst allowance.
- Request bodies: up to 64 KB. Asset names: up to 100 characters.
- Hosted comparison images: 10 a day per IP, generated on demand as PNG.
- Allow about 20 seconds when fetching a hosted image.
- Over a limit, the server answers HTTP 429. Responses to tool calls over the limit include `Retry-After`.

Limits may change as the service evolves.

## Examples

- [docs/examples.md](docs/examples.md)
- [examples/cursor-mcp.json](examples/cursor-mcp.json)
- [examples/vscode-mcp.json](examples/vscode-mcp.json)
- [examples/codex.md](examples/codex.md)
- [examples/claude.md](examples/claude.md)

## Visual gallery

These are comparison images that an MCP client can use in a post, bot reply, newsletter, or research brief.

| Example | Preview | Source |
| --- | --- | --- |
| Bitcoin vs British Pound comparison card | ![Bitcoin versus British Pound comparison export](examples/images/comparison-btc-gbp.jpg) | Static export example for [BTC vs GBP](https://marketcaper.com/btc/gbp) |
| NVIDIA vs Ethereum comparison card | ![NVIDIA versus Ethereum comparison export](examples/images/comparison-nvda-eth.jpg) | Static export example for [NVDA vs ETH](https://marketcaper.com/nvda/eth) |

Both cards are static exports, so their figures date from when they were made. Use the linked comparison page for current values.

## License

MIT. See [LICENSE](LICENSE).

## Security

Please do not report security issues publicly. See [SECURITY.md](SECURITY.md).
