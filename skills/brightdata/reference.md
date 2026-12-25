# Bright Data CLI — reference

## Full command surface

| Command | Purpose |
|---------|---------|
| `login` / `logout` | OAuth (`-k` key, `-d` device flow for SSH, `-g` GitHub CLI, `-c` customer ID), clear credentials |
| `scraper create/run/heal/approve` | Scraper Studio lifecycle |
| `scrape <url>` | Web Unlocker — one page (`-f markdown\|html\|screenshot\|json`) |
| `search <query>` | SERP API — Google/Bing/Yandex as structured JSON |
| `discover <query>` | AI intent search: fans out to multiple queries, reranks |
| `pipelines search\|info\|run\|status\|results\|refresh` | Pre-built Web Scraper API catalog (1,200+ scrapers) |
| `browser` | Remote browser sessions |
| `budget` / `zones` | Balance, per-zone spend, zone management |
| `config get\|set` / `init` | CLI config, setup wizard |
| `skill list\|add` | Install Bright Data agent skills |
| `add mcp --agent <a>` | Wire the MCP server into a coding agent |

Global flags: `-k, --api-key <key>`, `--timing`, `-v, --version`.
Output flags on most commands: `-o <path>`, `--json`, `--pretty`.

## Command flags that matter

`scrape` — `-f, --format markdown|html|screenshot|json` (default `markdown`),
`--country <code>`, `--zone <name>`, `--mobile`, `--async`.

`search` — `--engine google|bing|yandex`, `--country <code>`, `--language <code>`,
`--page <n>` (0-indexed), `--type web|news|images|shopping`, `--device desktop|mobile`.

`scraper create` — `<description>` max 500 chars; `--name <name>`,
`--deliver-webhook <url>`, `--timeout <seconds>` (default 600), `--max-retries <n>`
(default 4), `--no-retry`.

`scraper run` — `--urls <list>` (comma-separated batch via `/dca/trigger`),
`--input-file <path>` (newline URLs or JSON array), `--sync` + `--sync-timeout <25-50>`
(single-URL `/dca/crawl`), `--timeout <seconds>` (default 600; batch 3600), `--name`,
`--version`.

`scraper heal` — `<prompt>` max 1,000 chars; `--url <url>` (verification target),
`--auto-approve`, `--auto-save` (with `--auto-approve`), `--timeout <seconds>` (default 600),
`--max-retries <n>` (default 4), `--no-retry`.

`scraper approve` — `--reject`, `--auto-save`, `--url <url>`, `--timeout <seconds>`.

`pipelines run` — `--input <json|@file>`, `--limit-per-input <n>` (`discover_by_*` only,
1–1000, default 10; every record is billed), `--async`, `--format json|csv|ndjson|jsonl`,
`--timeout <seconds>` (default 600).

`pipelines status` / `results` — `status <snapshot_id> [--wait] [--timeout <seconds>]`;
`results <snapshot_id> [--format json|csv|ndjson|jsonl]`.

## SERP JSON shape

`bdata search --json` returns far more than ten links. Top-level keys:

- `organic` — ranked results (`rank`, `title`, `link`, `description`)
- `people_also_ask` — PAA questions
- `related` — related searches
- `navigation`, `pagination`, `general` (includes `results_cnt`)
- Feature blocks appear conditionally: `snack_pack` + `snack_pack_map` (local pack),
  `hotels_selection`, and others depending on query intent

Not every key is present on every query — always use `.get()` rather than direct indexing.

Useful for SEO work: `site:domain.com <brand>` queries reveal directory listing gaps, but
**verify hits by scraping the page** — `site:` matches produce false positives on
similarly-named entities.

## Pre-built pipelines (CLI 0.4.0+)

Hardcoded pipeline types and `bdata pipelines list` were removed in CLI `0.4.0`. Discover
and run any of the 1,200+ Web Scraper API scrapers by `dataset_id` and `method`:

```bash
# 1. Find a scraper by site or data type
bdata pipelines search "amazon reviews"

# 2. Inspect available methods, input fields, and sample input
bdata pipelines info <dataset_id> [method]

# 3. Run on URLs, field flags, or JSON input
bdata pipelines run <dataset_id> collect_by_url "<url>" --pretty
bdata pipelines run <dataset_id> discover_by_keyword --keyword "laptop" --limit-per-input 5

# 4. Or run asynchronously and fetch results later
bdata pipelines run <dataset_id> collect_by_url "<url>" --async
bdata pipelines status <snapshot_id> --wait
bdata pipelines results <snapshot_id> --pretty

# Force-reload the local scraper catalog (normally refreshed daily)
bdata pipelines refresh
```

These return deep structured records (for example, YouTube video scrapers return full
transcripts, per-line timestamps, engagement counts, tags, and related videos).

## Trigger API

Auth on every call: `Authorization: Bearer $BRIGHTDATA_API_KEY`, `Content-Type: application/json`.

### Batch — any number of URLs

```
POST https://api.brightdata.com/dca/trigger?collector=c_...&queue_next=1
```

Body is a JSON **array** matching the collector's input schema (default: a `url` field):

```json
[{"url": "https://example.com/a"}, {"url": "https://example.com/b"}]
```

Returns `{"collection_id": "j_...", "start_eta": "..."}` immediately.

Optional query params: `version=dev`, `name=<label>`, `queue=<group>`, `deadline=1h|30m|45s`,
`no_downloads=1`, `confirm_cancel=1`, `notify=<url-encoded JSON>`, `deliver=<url-encoded JSON>`.

Then poll every 5s:

```
GET https://api.brightdata.com/dca/dataset?id=j_...
```

Returns `{"status": "building"}` while running, then the JSON array of results.

### Real-time — single URL

```
POST https://api.brightdata.com/dca/crawl?collector=c_...&timeout=50s
```

`timeout` is **required**, between `25s` and `50s`. Body is a **single object**, not an array.
`200` returns the data directly. `202` means it exceeded the window and returns
`{"error": "crawl_results_timeout", "response_id": "..."}` — fall back to the batch path.

### ID conventions

- `c_*` — Collector ID, the published scraper. Stable across heals.
- `j_*` — Collection/snapshot ID, one run.
- `sd_*` — snapshot ID returned by `pipelines`.

## Credential storage

| Platform | Path |
|----------|------|
| macOS | `~/Library/Application Support/brightdata-cli/` |
| Linux | `~/.config/brightdata-cli/` |
| Windows | `%APPDATA%\brightdata-cli\` |

`credentials.json` (restricted perms) and `config.json` (zones, prefs).
Resolution order: CLI flags → env vars → `config.json` → defaults.

## Docs

- Coding-agent prompts: https://docs.brightdata.com/datasets/scraper-studio/coding-agent-prompts
- Build with the CLI: https://docs.brightdata.com/datasets/scraper-studio/build-with-the-cli
- CLI overview: https://docs.brightdata.com/cli/overview
- Scraper type walkthrough: https://docs.brightdata.com/datasets/scraper-studio/ai-agent
- API quickstart: https://docs.brightdata.com/api-reference/scraper-studio-api/Getting_started_with_the_API
- Free tier: https://docs.brightdata.com/general/account/billing-and-pricing/free-tier
