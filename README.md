<p align="center">
  <a href="https://cardweather.com"><img src="https://cardweather.com/card-weather-mcp-banner.svg" alt="Card Weather by Zveno: dated, sourced rules for crypto cards, right inside your AI assistant" width="100%"></a>
</p>

<p align="center">
  <a href="https://cardweather.com"><img src="https://img.shields.io/badge/web-cardweather.com-f4b63f?style=flat&labelColor=132c57" alt="cardweather.com"></a>
  <a href="https://zveno.co"><img src="https://img.shields.io/badge/by-zveno.co-2f6bff?style=flat&labelColor=132c57" alt="zveno.co"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=cardweather"><img src="https://img.shields.io/badge/MCP-Official%20Registry-2f6bff?style=flat&labelColor=132c57" alt="Official MCP Registry"></a>
  <img src="https://img.shields.io/badge/auth-none-9ec5ee?style=flat&labelColor=132c57" alt="No auth">
  <img src="https://img.shields.io/badge/price-free-f4b63f?style=flat&labelColor=132c57" alt="Free">
</p>

# Card Weather: crypto card rules

Crypto card rules change all the time. Fees move, cashback gets cut, a country drops off the list, and half the internet is still quoting last year's numbers.

So we keep the record. **Card Weather** is a dated, sourced log of crypto debit card rules: fees, FX markups, cashback and how it's paid, spending limits, the countries each card works in, exclusions, promotions and recent changes.

Every fact carries its source and the day it was checked, with an honest label:

- **VERIFIED**: we saw it on the issuer's own page
- **REPORTED**: another source says so, and the issuer hasn't confirmed it
- **UNKNOWN**: no checked source gives it, so we don't guess

Plug it into your AI assistant and it stops making card rules up. Read-only, free, no sign-in. Facts only, not financial advice.

## Connect in 30 seconds

There's nothing to install. The server is hosted.

- **MCP endpoint (Streamable HTTP):** `https://mcp.cardweather.com`
- **Auth:** none
- **Claude:** find **Card Weather** in the Claude Connectors Directory
- **Registry name:** `com.cardweather.mcp/card-rules` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=cardweather)
- **REST API:** `https://mcp.cardweather.com/v1` ([OpenAPI 3.1](https://mcp.cardweather.com/openapi.json), [docs](https://mcp.cardweather.com/docs))

Any MCP client that takes a remote URL can add it:

```json
{
  "mcpServers": {
    "card-weather": { "url": "https://mcp.cardweather.com" }
  }
}
```

## Try asking

- "Which crypto cards work in Brazil and pay cashback in USDC?"
- "What's the FX markup on the Bitget card, and when was it last checked?"
- "What changed on crypto card rules in the last 30 days?"
- "Someone says this card has no ATM fees. Is that true?"
- "My card is closing. What are the closest alternatives?"
- "What would 1,000 EUR a month of spending cost on each card?"

## Tools

| Tool | What it does |
| --- | --- |
| `list_cards` | List covered cards |
| `get_card_rules` | Get a card's rules |
| `get_recent_changes` | Recent rule changes |
| `get_changes_since` | Changes since your last visit |
| `get_change` | Get one change |
| `get_promotions` | Card promotions |
| `check_claim` | Check a statement about a card |
| `get_card_basics` | A card's basic facts |
| `find_cards` | Find cards that meet stated needs |
| `get_availability` | Where a card works |
| `get_field_reports` | What cardholders report worked or was declined |
| `get_exclusions` | What a card will not do |
| `get_stability` | How often a card's rules change |
| `get_myths` | Common wrong claims about a card |
| `estimate_cost` | What a card would cost and earn for a spending pattern |
| `report_gap` | Tell us what the record is missing |
| `find_alternatives` | Cards closest to one card |
| `get_receipt` | A rule's receipt, as it stood on a date |
| `check_page` | Is this page about a card out of date? |
| `get_climate` | Yesterday's Weather: how much of the web is out of date |
| `get_fix` | Fix card for a page |
| `check_text` | Fact guard: check card claims in a text |

## Talk to us. Seriously.

We built this for you, and we want to hear all of it: the good, the bad, the "why doesn't it do X".

- Spotted a wrong fee or a stale rule? **[Open an issue](../../issues/new)**. That's the most valuable thing you can give us.
- Missing your card, your country or a field you need? Open an issue, or let your assistant call `report_gap` right from the chat.
- Built something on top of Card Weather? Tell us. We'd love to show it off.
- Rather write privately? **hello.zveno@gmail.com**. A human reads every message.

No question is too small. Every report makes the record better for the next person.

## Try it on Glama

Browse every tool, check the quality score and test the server live in the MCP Inspector on its [Glama connector page](https://glama.ai/mcp/connectors/com.cardweather.mcp/card-rules).

## Links

- **Card Weather:** [cardweather.com](https://cardweather.com)
- **Zveno:** [zveno.co](https://zveno.co)
- **Docs:** [mcp.cardweather.com/docs](https://mcp.cardweather.com/docs)
- **Privacy:** [mcp.cardweather.com/privacy](https://mcp.cardweather.com/privacy)

## License

The files in this repository (this README, `server.json` and `LICENSE`) are under the [MIT License](LICENSE). That's it. The Card Weather data, everything served by mcp.cardweather.com and cardweather.com, and the server's source code are not in this repo and are not covered by it: they stay Zveno's, under the terms on [cardweather.com](https://cardweather.com). The Card Weather and Zveno names and logos are not licensed either.

<p align="center">
  <a href="https://cardweather.com"><img src="https://cardweather.com/card-weather-mark-animated-light.svg" width="72" alt="Card Weather"></a>
</p>

<p align="center">Made with care by <a href="https://zveno.co">Zveno</a>.</p>
