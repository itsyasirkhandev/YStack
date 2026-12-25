---
name: brightdata
description: "Use when calling Bright Data MCP tools or bdata CLI, fetching blocked or JS-heavy web pages, running web/SERP searches, extracting structured data from major sites, or building/healing custom scrapers."
---

# Bright Data

Use Bright Data's hosted MCP server (`brightdata`) and the global `bdata` CLI for live web
search, unblocked page fetching, pre-built site extractors, and remote browser automation.

- Read [`reference.md`](reference.md) for full CLI flags, SERP JSON shape, the 43 pre-built
  pipeline types, and the trigger API.
- Read [`scraper-studio.md`](scraper-studio.md) only when the user explicitly approves
  building, running, or healing a custom Scraper Studio scraper (`bdata scraper ...`).

## Free-plan routing (5,000 requests/month)

Stay on free-tier tools by default:

| Need | Preferred MCP tool | CLI equivalent |
|------|--------------------|----------------|
| Search the web (Bing/Google) | `search_engine` / `search_engine_batch` | `bdata search "<query>" --json` |
| Fetch one or up to 5 pages as Markdown | `web_fetch` / `scrape_batch` | `bdata scrape "<url>"` |
| AI-ranked multi-query discovery | — | `bdata discover "<question>"` |
| Structured data from a known major site | `search_scrapers` -> `get_scraper_details` -> `run_scraper` | `bdata pipelines <type> "<url>" --pretty` |
| JS-rendered or interactive page | `scraping_browser_*` | `bdata browser ...` |

Check `search_scrapers` (MCP) or `bdata pipelines list` (CLI) before considering any custom
scraper — Amazon, LinkedIn, TikTok, Instagram, YouTube, Reddit, Zillow, Walmart, eBay, Etsy,
Crunchbase, Google Maps, X, npm, and PyPI already have pre-built extractors.

## Paid tools (require explicit user approval)

Do not call these unless the user explicitly asks and approves paid usage:

- Marketplace and LinkedIn dataset tools (`business_search`, `search_dataset`,
  `list_marketplace_datasets`, `query_dataset`, `collect_dataset`)
- `chatgpt_ai_insights`
- `bdata scraper create` (5–25 minute custom builds billed to pay-as-you-go credits)

## CLI auth check

Use the globally installed `bdata` (or `brightdata`) binary directly; fall back to
`npx -p @brightdata/cli bdata` only if not installed globally.

```bash
bdata zones --json    # verifies auth without printing credentials
```

Avoid `bdata budget` as an auth check: scoped API keys often return HTTP `403` on billing
endpoints even when search, scraping, and MCP work.

Credentials live in `~/.config/brightdata-cli/` (Linux) or
`~/Library/Application Support/brightdata-cli/credentials.json` (macOS). Never print that
file or the API key. For headless / CI environments, set `BRIGHTDATA_API_KEY`.

## Gotchas

- **Quote every URL.** Shells glob on `?` and `&`, breaking unquoted query strings before
  the CLI runs.
- **Never pipe long CLI runs into `head`.** It SIGPIPEs the poller and loses the result.
  Write to `-o <file>` and read the file.
- **Paginate large `web_fetch` results.** Pages cut at 40,000 characters return a
  `snapshot_id` and `start` in `next` to read the rest at no extra cost.
- **Keep scraper output bounded.** Set a low `limit_per_input` on `discover_by_*` runs so
  records do not flood context.
- **Public data only.** Do not target login-walled or paywalled pages.
- **Mask keys.** Never print `credentials.json`, `.env`, or raw tokens.
