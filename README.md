# Card Weather: crypto card rules

Dated, sourced rules for crypto debit cards: fees, FX markups, cashback and how it's paid, spending limits, the countries each card works in, exclusions, promotions and recent changes.

Every fact carries its source and the date it was checked, labelled **VERIFIED** (the issuer's own page), **REPORTED** (another source) or **UNKNOWN**. Read-only, free, no sign-in. Facts only, not financial advice.

This repository holds the public listing files for the hosted server. The server itself runs at the address below; there is nothing to install.

## Connect

- **MCP endpoint (Streamable HTTP):** `https://mcp.cardweather.com`
- **Auth:** none
- **Registry name:** `com.cardweather.mcp/card-rules` ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=cardweather))
- **Claude:** listed in the Claude Connectors Directory as Card Weather
- **REST API:** `https://mcp.cardweather.com/v1` ([OpenAPI 3.1](openapi.json), [docs](https://mcp.cardweather.com/docs))

Any MCP client that takes a remote URL can add it, for example:

```json
{
  "mcpServers": {
    "card-weather": { "url": "https://mcp.cardweather.com" }
  }
}
```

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

## Example prompts

- "Which crypto cards work in Brazil and pay cashback in USDC?"
- "What is the FX markup on the Bitget card, and when was it last checked?"
- "What changed on crypto card rules in the last 30 days?"
- "Is it true that this card has no ATM fees? Check the claim."
- "My card is closing. What are the closest alternatives?"
- "What would 1,000 EUR a month of spending cost on each card?"

## Links

- Website: https://cardweather.com
- Docs: https://mcp.cardweather.com/docs
- Privacy: https://mcp.cardweather.com/privacy
- Contact: hello.zveno@gmail.com

Made by Zveno.
