---
name: brightdata-scraper-studio
description: "Use when using Bright Data MCP tools (web_fetch, search_engine, scrapers, scraping_browser) or Bright Data CLI (bdata/brightdata) for web search, fetching pages, structured extraction, or Scraper Studio custom scrapers. Triggers on 'bright data', 'brightdata', 'bdata', 'scraper studio', 'build a scraper', 'collector ID', 'scraper broke', 'scrape this site'."
---

# Bright Data (Free-Plan MCP, CLI, and Scraper Studio)

Use Bright Data's hosted MCP tools and `bdata` CLI for live web search, page fetching,
pre-built site extractors, and (when explicitly requested) custom Scraper Studio builds.

## Free-plan routing (5,000 requests/month)

Stay on tools covered by the monthly free tier by default:

| Need | Preferred MCP tool | CLI equivalent |
|------|--------------------|----------------|
| Search the web (Bing/Google) | `search_engine` / `search_engine_batch` | `bdata search "<query>" --json` |
| Fetch one or up to 5 pages as Markdown | `web_fetch` / `scrape_batch` | `bdata scrape "<url>"` |
| AI-ranked multi-query discovery | — | `bdata discover "<question>"` |
| Structured data from a known major site | `search_scrapers` -> `get_scraper_details` -> `run_scraper` | `bdata pipelines <type> "<url>" --pretty` |
| JS-rendered or interactive page | `scraping_browser_*` | `bdata browser ...` |

### Paid / non-free tools (require explicit user approval)

Do **not** call these unless the user explicitly asks and approves paid usage:

- Marketplace and LinkedIn dataset tools (`business_search`, `search_dataset`,
  `list_marketplace_datasets`, `query_dataset`, `collect_dataset`)
- `chatgpt_ai_insights`
- `bdata scraper create` (custom Scraper Studio builds take 5–25 minutes and consume
  pay-as-you-go credits)

## Setup and auth check

Use the globally installed `bdata` (or `brightdata`) binary directly. If a machine does not
have `@brightdata/cli` installed globally, run via `npx -p @brightdata/cli bdata`.

```bash
bdata zones --json    # verifies auth without printing credentials
```

Avoid `bdata budget` as an auth check: scoped API keys often return HTTP `403` on billing
endpoints even when scraping, search, and MCP work normally.

Credentials live in `~/.config/brightdata-cli/` (Linux) or
`~/Library/Application Support/brightdata-cli/credentials.json` (macOS). Never print that
file or the API key. For headless / CI environments, set `BRIGHTDATA_API_KEY`.

## Check for a faster path before building a custom scraper

**Never build a custom scraper before checking whether a free-tier tool or pre-built
extractor already answers the question.** Building takes 5–25 minutes; the paths above return
in seconds.

Run `bdata pipelines list` (or MCP `search_scrapers`) to check pre-built extractors for
Amazon, LinkedIn, TikTok, Instagram, YouTube, Reddit, Zillow, Walmart, eBay, Etsy,
Crunchbase, Google Maps, X, npm, PyPI, and more. Reserve Scraper Studio for niche or custom
sites without a pre-built extractor.

See [reference.md](reference.md) for the full pipeline list and the trigger API.

## Pick the scraper type (Scraper Studio)

When the user explicitly approves building a custom scraper, choose the exact shape up front:

| Type | You give it | You get back |
|------|-------------|--------------|
| PDP | a list of item URLs | one row per URL, full detail |
| Discovery | a category or listing URL | every item on that listing |
| Discovery + PDP | a category URL | every item, plus full detail each |
| Search | a keyword (+ optional country) | Discovery or Discovery+PDP shape |
| Sitemap | a site URL | full per-page detail for every URL on the site |

Name the type explicitly in the description passed to `create` (for example, "crawl the entire
sitemap and return..." or "discover every product on this listing and return..."). Ambiguous
descriptions produce the wrong shape and double build time.

Sitemap is the right choice for docs sites, blogs, and changelogs feeding a RAG pipeline.

## Build, run, heal (Scraper Studio)

```bash
# 1. Build (5-25 min; ask user approval first). Returns a Collector ID (c_*).
bdata scraper create "<url>" "<what to extract, and which of the 5 shapes>"

# 2. Run.
bdata scraper run <collector_id> "<url>" --pretty
bdata scraper run <collector_id> "<url>" -o out/data.json

# 3. Site changed? Heal in place. Keeps the same Collector ID. Under 1,000 chars.
bdata scraper heal <collector_id> "<what broke>" --url "<url>"

# 4. Review the approval envelope, then commit.
bdata scraper approve <collector_id> --url "<url>"
bdata scraper approve <collector_id> --reject
```

Heal also extends a working scraper to capture extra fields alongside existing ones. It stops
at an approval gate by default (`--auto-approve` for unattended runs). `--max-retries <n>`
(default 4) handles HTTP 429.

## Pin the Collector ID

After a successful build, record the ID in the project's `AGENTS.md` (or rules file) so
future sessions reuse it instead of rebuilding:

```
SCRAPER_STUDIO_COLLECTOR_ID=c_your_id_here
USAGE="bdata scraper run $SCRAPER_STUDIO_COLLECTOR_ID <url> --pretty"
TARGET=https://...
```

Healing preserves the Collector ID, so downstream triggers and schedules keep working.

## The Collector ID is a live API endpoint

A built scraper is immediately callable over HTTP with no deployment step:

```bash
curl -X POST "https://api.brightdata.com/dca/trigger?collector=$COLLECTOR_ID&queue_next=1" \
  -H "Authorization: Bearer $BRIGHTDATA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[{"url": "https://example.com/a"}, {"url": "https://example.com/b"}]'
```

This returns a `j_*` collection ID; poll `GET /dca/dataset?id=j_...` every 5 seconds until it
stops returning `{"status":"building"}`. For a single URL under 50 seconds, use `/dca/crawl`
instead to return data directly. Details are in [reference.md](reference.md).

## Gotchas

- **Quote every URL.** Shells glob on `?` and `&`, so unquoted query strings fail before the
  CLI runs.
- **Never pipe a long-running command into `head`.** It SIGPIPEs the poller mid-run and loses
  the result. Write with `-o <file>` and read the file instead.
- **Verify example URLs before demoing.** Dead targets return `{"error": "dead_page"}`
  rather than failing loudly at the CLI level.
- **`create` is slow and paid.** Budget 5–25 minutes and confirm with the user before starting.
- **Public data only.** Do not target login-walled or paywalled pages.
- **Mask keys.** Never print `credentials.json`, `.env`, or raw API tokens.
- **Large MCP outputs:** `web_fetch` truncates pages at 40,000 characters and returns a
  `snapshot_id` + `start` in `next` so you can read the rest at no extra cost. Keep
  `limit_per_input` low on scraper runs so records do not flood context.

## Related

- Hosted MCP endpoint: `https://mcp.brightdata.com/mcp` (configured in T3 Code as `brightdata`).
- Bright Data's built-in CLI skill list: `bdata skill list`.
