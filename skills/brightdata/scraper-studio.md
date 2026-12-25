# Bright Data Scraper Studio

Disclosed reference for [`brightdata`](SKILL.md). Open this file only when the user
explicitly approves building, running, or healing a custom Scraper Studio scraper.

Always verify first that `web_fetch`, `search_engine`, `bdata discover`, and pre-built
`search_scrapers` / `bdata pipelines` do not already solve the task. `bdata scraper create`
takes 5–25 minutes and consumes pay-as-you-go credits.

## Pick the scraper type

Choose and name the exact shape in the prompt passed to `create` so you do not pay build
time twice:

| Type | You give it | You get back |
|------|-------------|--------------|
| PDP | a list of item URLs | one row per URL, full detail |
| Discovery | a category or listing URL | every item on that listing |
| Discovery + PDP | a category URL | every item, plus full detail each |
| Search | a keyword (+ optional country) | Discovery or Discovery+PDP shape |
| Sitemap | a site URL | full per-page detail for every URL on the site |

State the shape explicitly (for example, "crawl the entire sitemap and return..." or
"discover every product on this listing and return..."). Sitemap is the right shape for docs
sites, blogs, and changelogs feeding a RAG pipeline.

## Build, run, heal, approve

```bash
# 1. Build (5-25 min; confirm approval with user first). Description max 500 chars. Returns a Collector ID (c_*).
bdata scraper create "<url>" "<what to extract, and which of the 5 shapes>"

# 2. Run (async default, batch via --urls / --input-file, or --sync for <50s single URL).
bdata scraper run <collector_id> "<url>" --pretty
bdata scraper run <collector_id> "<url>" --sync
bdata scraper run <collector_id> --urls "<url1>,<url2>" -o out/data.json
bdata scraper run <collector_id> --input-file urls.txt -o out/data.json

# 3. Site changed or fields added? Heal in place (keeps the same Collector ID). Under 1,000 chars.
bdata scraper heal <collector_id> "<what broke>" --url "<url>"

# 4. Review the approval envelope, then commit or reject.
bdata scraper approve <collector_id> --url "<url>" --auto-save
bdata scraper approve <collector_id> --reject
```

Heal also extends a working scraper with additional fields. It stops at an approval gate by
default (`--auto-approve` for unattended runs, optionally with `--auto-save` to save the
healed template automatically). Use `--max-retries <n>` (default 4) for HTTP 429 handling.

## Pin the Collector ID

After a successful build, record the Collector ID in the project's `AGENTS.md` (or rules
file) so future sessions run it instead of rebuilding:

```text
SCRAPER_STUDIO_COLLECTOR_ID=c_your_id_here
USAGE="bdata scraper run $SCRAPER_STUDIO_COLLECTOR_ID <url> --pretty"
TARGET=https://...
```

Healing preserves the Collector ID, so downstream triggers and schedules continue working.

## Trigger API

A built scraper is immediately callable as an HTTP endpoint with no deployment step:

```bash
curl -X POST "https://api.brightdata.com/dca/trigger?collector=$COLLECTOR_ID&queue_next=1" \
  -H "Authorization: Bearer $BRIGHTDATA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '[{"url": "https://example.com/a"}, {"url": "https://example.com/b"}]'
```

This returns a `j_*` collection ID; poll `GET /dca/dataset?id=j_...` every 5 seconds until it
stops returning `{"status":"building"}`. For a single URL under 50 seconds, use `/dca/crawl`
to return data directly. See [`reference.md`](reference.md) for details.
