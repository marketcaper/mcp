# Examples

These examples are prompts and workflows for MCP-compatible clients. They intentionally do not include private keys, secrets, or application source code.

## Visual gallery

Marketcaper MCP can provide hosted PNGs alongside cited comparison data. The images below are checked-in examples for client builders and content teams.

### Cross-asset comparison exports

Bitcoin compared with the British Pound FX market-cap scale:

![Bitcoin versus British Pound comparison export](../examples/images/comparison-btc-gbp.jpg)

Current source page: https://marketcaper.com/btc/gbp

NVIDIA compared with Ethereum's market cap:

![NVIDIA versus Ethereum comparison export](../examples/images/comparison-nvda-eth.jpg)

Current source page: https://marketcaper.com/nvda/eth

These JPEGs are static export examples. Their displayed values are captures from when they were created, so agents should cite and link the current canonical comparison page rather than treating the image as a live quote.

## Social comparison post

Prompt:

```text
Use Marketcaper MCP to compare BTC and ETH. Create one short social post with a source link and, if available, a hosted comparison image.
```

Recommended tool:

```text
compare_assets_pack
```

Publishing guidance:

- Use the returned short post as a draft, not as investment advice.
- Include the returned `source_url` or `citation_text`.
- If an image URL is returned, attach the PNG or link the image with the canonical pair URL.

## Telegram or Discord bot reply

Prompt:

```text
A user asks: "Is NVIDIA bigger than Apple today?" Use Marketcaper MCP to answer briefly with numbers and a citation.
```

Recommended tool:

```text
compare_assets
```

Reply shape:

```text
NVIDIA is [larger/smaller] than Apple on Marketcaper's current market cap scale. Source: [source_url]
```

## Newsletter comparison card

Prompt:

```text
Create a short newsletter card comparing NVIDIA and Bitcoin by market cap. Include the hosted image URL and cite Marketcaper.
```

Recommended tool:

```text
compare_assets_pack
```

Output guidance:

- Keep commentary high level.
- Include the returned image URL only if the client can fetch and display PNGs.
- Cite the returned `source_url` or `citation_text`.

## Research assistant comparison

Prompt:

```text
Compare World GDP and Bitcoin using Marketcaper MCP. Explain the size relationship and cite the canonical Marketcaper page.
```

Recommended tool:

```text
compare_assets
```

Output guidance:

- Preserve category wording: GDP vs market cap.
- Avoid pretending GDP is a company market cap.
- Cite the returned source URL.

## What-if price card

Prompt:

```text
Create a cited comparison pack for XRP at Bitcoin size. Include a hosted image if available.
```

Recommended tool:

```text
compare_assets_pack
```

Output guidance:

- Use the returned calculated price wording.
- Add a clear citation.
- Do not call the result a forecast or price target.

## Bad use cases

Do not use Marketcaper MCP for:

- Automated trading.
- Portfolio monitoring.
- Backtesting.
- Technical analysis signals.
- Bulk extraction of all assets or all pairs.
- Repackaging Marketcaper data as a competing database.
