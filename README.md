# Bride To Be Finds: bachelorette and wedding product search for AI assistants (remote MCP server)

Search AliExpress for bachelorette (hen party), bridal shower and wedding products from Claude, ChatGPT, Cursor, VS Code, Cline or any MCP client, by theme, colour and item, typed in any language, with prices in the shopper's currency and labels for what a listing cannot prove; and read Bride To Be Finds' planning guides (veil lengths, when to order before the date, bachelorette checklist and themes, how many favors and balloons, cake toppers, neon signs, henna night and more).

- **Endpoint:** `https://bridetobefinds.com/mcp` (Streamable HTTP)
- **No install, no account, no API key:** a hosted, read-only server
- **Official MCP Registry:** `com.bridetobefinds/search`
- **Docs:** https://bridetobefinds.com/mcp · **Website:** https://bridetobefinds.com · **Guides:** https://bridetobefinds.com/guides/ · **Order-by date tool:** https://bridetobefinds.com/tools/order-by-date/

## Why it exists

Party and wedding searches on a marketplace mix in birthday and baby-shower decorations, licensed character prints and adult novelty items, and most listings ship from China, so the date matters as much as the price. Bride To Be Finds understands party themes (disco cowgirl, last disco, pearls and bows, rose gold, sage green), keeps wedding queries to wedding items, removes adult novelty and unlicensed character listings, and labels each listing honestly:

- **"925 silver" is the seller's claim**, and gold-coloured jewellery is **plated, not solid gold**
- **glass and ceramic** items can break in transit: order a spare
- a **veil's length** is shown when the title gives it, otherwise a reminder to check it in cm
- **balloons arrive flat**; helium and a pump are usually not included
- **real-flame candles**: check the venue allows them; LED items often come without batteries
- **personalised** items need the names and date sent to the seller and a few extra days
- a **cake topper is decoration, not food**
- the price shown is the **cheapest option**: check how many pieces it is

## Connect

```json
{
  "mcpServers": {
    "bridetobefinds": {
      "type": "http",
      "url": "https://bridetobefinds.com/mcp"
    }
  }
}
```

| Client | How |
|---|---|
| Claude (web / desktop) | Settings → Connectors → Add custom connector → URL `https://bridetobefinds.com/mcp` |
| Claude Code | `claude mcp add --transport http bridetobefinds https://bridetobefinds.com/mcp` |
| Cursor | Install this plugin, or add the JSON above to `~/.cursor/mcp.json` |
| VS Code | Command Palette → *MCP: Add Server* → HTTP → `https://bridetobefinds.com/mcp` |
| Cline / Kilo / Windsurf | Add a remote server with type `streamableHttp` and the URL above |
| Clients without HTTP support | `npx -y mcp-remote https://bridetobefinds.com/mcp` |

See [llms-install.md](llms-install.md) for step-by-step instructions an AI agent can follow.

## Tools

All three tools are read-only.

### `search_wedding_products`

| Parameter | Type | Notes |
|---|---|---|
| `query` | string, **required** | any language, e.g. "disco cowgirl bachelorette decorations", "bride to be sash", "cathedral wedding veil", "sage green table runner", "JGA Deko", "enterrement de vie de jeune fille" |
| `country` | string | ISO 3166-1 alpha-2 delivery country (`US`, `GB`, `DE`, `FR`, `AU`, `IL`…). Default `US` |
| `max_results` | integer | 1-20, default 8 |
| `max_usd` | number | Budget ceiling in US dollars |

Returns listings with the starting price in the delivery country's currency, orders, feedback, link and labels, plus a link to all results on bridetobefinds.com.

### `search_guides`
Searches the site's guides, tools and category pages. Returns title, URL, summary, sections and the questions each page answers.

### `get_guide`
Returns one page as Markdown, by a URL from `search_guides`.

## Prompts

- `plan_bachelorette`: turn a theme and a guest count into a shopping list, each item backed by a real listing
- `wedding_table_budget`: count and price centrepieces and favors for a guest count

## Notes

- Prices come from AliExpress at the time of the search and change often.
- Most listings ship from China: allow 2-4 weeks, and see https://bridetobefinds.com/tools/order-by-date/ for the last safe order date.
- Listing links are affiliate links: Bride To Be Finds may earn a commission at no extra cost to the buyer. Results are not paid placements.
- Privacy: https://bridetobefinds.com/privacy/ · Contact: shop@alifindme.com

Bride To Be Finds is a [OneFindMe](https://onefindme.com/) project.

## License

MIT
