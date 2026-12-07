# Tool Reference

Public endpoint:

```text
https://marketcaper.com/api/mcp
```

No API key is required. Rate limits apply.

Always cite `source_url`, `canonical_url`, or `citation_text` when using Marketcaper output in generated content.

## get_asset_snapshot

Use this when an agent needs one asset's latest available Marketcaper snapshot.

Typical use cases:

- "What is Bitcoin's current Marketcaper size context?"
- "Show NVIDIA market cap and source URL."
- "Resolve World GDP as an asset and cite it."

Inputs commonly include:

- `asset`: ticker, slug, symbol, or recognizable name (up to 100 characters).
- `response_format`: use `json` for parser-friendly output.

Good output handling:

- Show the returned asset name, category, metric label, metric value, and source URL.
- Use the returned citation rather than inventing your own source text.

## compare_assets

Use this when an agent needs a structured comparison between two assets.

Typical use cases:

- "Compare BTC and ETH by market cap."
- "Compare World GDP with United States GDP."
- "Compare Elon Musk net worth with Bitcoin market cap."

Inputs commonly include:

- `asset_a`: first asset ticker, slug, symbol, or name (up to 100 characters).
- `asset_b`: second asset ticker, slug, symbol, or name (up to 100 characters).
- `include_image`: true to get a hosted PNG image URL for the pair.
- `response_format`: use `json` for parser-friendly output.

Good output handling:

- Preserve the category-aware metric wording: market cap, AUM / fund size, net worth, FX market cap, or GDP.
- Include `source_url` or `canonical_url` in final answers.

## compare_assets_pack

Use this when an agent is creating content, not just answering a data question.

Typical use cases:

- Social post drafts.
- Telegram or Discord bot replies.
- Newsletter cards.
- Research assistant summaries.
- Visual comparison cards.

Inputs commonly include:

- `asset_a`
- `asset_b`
- `response_format`: `json` recommended.

The pack always includes a hosted PNG image URL (1380 x 840).

Good output handling:

- Use `short_post` or share payload fields as draft text.
- Attach or link the hosted PNG when provided.
- Cite `source_url` or `citation_text`.
- Do not present output as investment advice.

## Limits and Safety

- Tool calls (`tools/call`): 10 a minute per IP. Every call in a batch counts.
- All requests to the endpoint: 30 a minute per IP, with a short burst allowance.
- Request bodies: up to 64 KB. The endpoint accepts POST only.
- Hosted comparison images: 10 a day per IP, generated on demand. Allow about 20 seconds to fetch one.
- Do not use the MCP server for bulk/list-all extraction, trading automation, portfolio monitoring, technical analysis, or backtesting.
