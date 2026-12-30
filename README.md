# YStack

YStack stores 28 reusable coding agent skills under `skills/`. Each skill sits in its own directory with a `SKILL.md` file and any scripts, guides, or reference files that the skill uses at runtime.

You can use these skills with Google Antigravity, Claude Code, Codex, Cursor, and other coding agents that read the `SKILL.md` format.

## Install

### Install with the skills CLI

Run this command to select and install skills from GitHub:

```sh
npx skills add itsyasirkhandev/YStack
```

### Install globally for Google Antigravity

Google Antigravity discovers machine-wide skills in `~/.gemini/config/skills/` and project skills in `.agents/skills/` at a repository root. Project skills override global skills when both use the same name.

Clone YStack and copy every skill directory into your global skills folder:

```sh
git clone https://github.com/itsyasirkhandev/YStack.git
mkdir -p ~/.gemini/config/skills
cp -a YStack/skills/. ~/.gemini/config/skills/
```

To install a single skill instead, copy its full directory rather than `SKILL.md` alone. Several skills read sibling directories such as `scripts/`, `references/`, `guides/`, or `ui-ux-pro-max/` when they run.

After you install or update skills, start a new agent session so Antigravity loads the updated skill metadata.

## Invocation defaults

The repository uses two invocation settings:

- 23 skills allow automatic model invocation. Your coding agent loads them when a task matches their description. `typescript-best-practices` also includes `paths: ["**/*.ts", "**/*.tsx"]` for agents that support path scoping.
- 5 skills from `backnotprop/pstack` (`architect`, `blast-radius`, `correct`, `create-verification-skill`, and `maintain-verification-skill`) set `disable-model-invocation: true` in `SKILL.md` and `allow_implicit_invocation: false` in `agents/openai.yaml`. Invoke those skills explicitly by name, such as `/architect` or `/correct`.

## Included skills

### UI, design, accessibility, and web standards

| Skill | Invocation | What it does |
| :--- | :--- | :--- |
| [antislop](skills/antislop/SKILL.md) | Auto | Checks UI code, layout, copy, and code comments against 40 rules in three tiers and requires a pass or fail delivery report. |
| [antislop-ui](skills/antislop-ui/SKILL.md) | Auto | Covers visual interface rules for color, layout, components, decoration, motion, and page performance. |
| [antislop-design](skills/antislop-design/SKILL.md) | Auto | Audits HTML, CSS, Tailwind, and React interfaces with a ban filter, reference catalogues, and a Python CSV design search tool in `ui-ux-pro-max/scripts/search.py`. |
| [antislop-human](skills/antislop-human/SKILL.md) | Auto | Checks WCAG contrast, keyboard navigation, focus states, and interaction affordances, and ships a Python contrast checker in `contrast-check.py`. |
| [antislop-layoutmobile](skills/antislop-layoutmobile/SKILL.md) | Auto | Enforces responsive layout rules for grids, breakpoints, horizontal overflow, and tap targets across screen widths. |
| [antislop-pixel](skills/antislop-pixel/SKILL.md) | Auto | Reproduces a web page or extracts a measured `design.md` specification from screenshots, live URLs, or screen recordings using Python capture and diff scripts. |
| [antislop-copywriting](skills/antislop-copywriting/SKILL.md) | Auto | Edits headlines, calls to action, and product prose to remove AI writing patterns and unsupported claims. |
| [antislop-code](skills/antislop-code/SKILL.md) | Auto | Removes generic AI-generated code comments while keeping useful comments and leaving executable code untouched. |
| [modern-web-guidance](skills/modern-web-guidance/SKILL.md) | Auto | Queries 217 bundled Chrome web platform guides for HTML, CSS, forms, accessibility, security, and client JavaScript. |

### Pull requests and agent workflows

| Skill | Invocation | What it does |
| :--- | :--- | :--- |
| [file-pr](skills/file-pr/SKILL.md) | Auto | Reviews the local diff against the base branch, checks for an existing pull request, and opens a concise pull request. |
| [babysit-pr](skills/babysit-pr/SKILL.md) | Auto | Monitors an open pull request through CI checks and review comments (`watch_pull_request` in T3 Code, or the bundled `scripts/pr-wait` watcher in Antigravity and other agents). |
| [leaving-pr-comments](skills/leaving-pr-comments/SKILL.md) | Auto | Prefixes agent-authored GitHub comments with a note callout that names the model and the account owner. |
| [modernize](skills/modernize/SKILL.md) | Auto | Rebases an older pull request and checks whether the original change still belongs on the current base branch. |
| [catch-up](skills/catch-up/SKILL.md) | Auto | Summarizes an older thread and helps close, rebase, or hand off stale work when you say "catch up" or "catch me up". |
| [council](skills/council/SKILL.md) | Auto | Runs three read-only model delegates from different providers in parallel to audit and score changes when you say "council". |
| [full-send](skills/full-send/SKILL.md) | Auto | Completes a task end to end and merges the pull request after checks pass when you say "full send". |
| [full-stop](skills/full-stop/SKILL.md) | Auto | Completes a task end to end until the pull request is ready to merge, without merging it, when you say "full stop". |
| [writing-for-subagents](skills/writing-for-subagents/SKILL.md) | Auto | Guides drafting, splitting, and pruning subagent dispatch briefs, with cold-start handoffs, write isolation, and return contracts in `DISPATCH-MECHANICS.md`. |
| [brightdata](skills/brightdata/SKILL.md) | Auto | Routes Bright Data MCP and CLI calls to free-tier web search, page fetching, pre-built extractors, and browser tools, guards paid tools behind approval, and discloses custom scraper workflows in `scraper-studio.md` and `reference.md`. |

### Engineering, verification, and documentation

| Skill | Invocation | What it does |
| :--- | :--- | :--- |
| [typescript-best-practices](skills/typescript-best-practices/SKILL.md) | Auto | Enforces TypeScript type safety in `.ts` and `.tsx` files with discriminated unions, branded types, `unknown`, `satisfies`, and boundary validation, with examples in `references/patterns.md`. |
| [tdd](skills/tdd/SKILL.md) | Auto | Writes a focused regression test that fails before a bug fix and passes after it when a cheap local test path exists. |
| [architect](skills/architect/SKILL.md) | Manual | Traces affected systems and compares two designs for types, signatures, and module boundaries before writing code. |
| [blast-radius](skills/blast-radius/SKILL.md) | Manual | Finds downstream breakage outside a diff and proves the main safety claim by running real code. |
| [create-verification-skill](skills/create-verification-skill/SKILL.md) | Manual | Inspects a codebase and writes a project-local `verify-<app>` skill that launches the app, drives user flows, and saves evidence. |
| [maintain-verification-skill](skills/maintain-verification-skill/SKILL.md) | Manual | Audits an existing verification skill against source code and live runs, and opens at most one pull request for proven fixes. |
| [correct](skills/correct/SKILL.md) | Manual | Groups repeated agent mistakes in a repository and prevents them with architecture, types, lints, or tests before adding prose rules. |
| [unslop](skills/unslop/SKILL.md) | Auto | Scans prose against numbered rules to remove common AI writing tells. |
| [technical-writing](skills/technical-writing/SKILL.md) | Auto | Applies Diátaxis modes, Google developer style, STE sentence rules, and Global English syntax to technical documentation. |

## Local adaptations

YStack adapts selected skills from `backnotprop/pstack` for standalone use:

- `typescript-best-practices` states the type safety and boundary validation rules inline instead of pointing to uninstalled principle skills.
- `architect` and `blast-radius` replace references to uninstalled skills with direct instructions and optional multi-model review via `council`.
- `typescript-best-practices`, `tdd`, `technical-writing`, and `unslop` remove `disable-model-invocation: true` and set `allow_implicit_invocation: true` so agents can load them automatically.
- `writing-for-subagents` combines the core agent-writing levers from `mattpocock/skills` and `itsyasirkhandev/skills` with a disclosed `DISPATCH-MECHANICS.md` guide for cold-start handoffs, write ownership, return contracts, and dispatch splitting.
- `brightdata` (renamed from `brightdata-scraper-studio`) focuses `SKILL.md` on free-plan MCP and `bdata` CLI routing, guards paid dataset and custom scraper calls behind user approval, uses `bdata zones --json` for auth checks, and moves Scraper Studio instructions into `scraper-studio.md`.

## Upstream sources

| Repository | Included skills |
| :--- | :--- |
| [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) | `antislop`, `antislop-code`, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile`, `antislop-pixel`, `antislop-ui` |
| [Vanszs/AntiSlopUI](https://github.com/Vanszs/AntiSlopUI) | `antislop-design` |
| [t3dotgg/tstack](https://github.com/t3dotgg/tstack) | `babysit-pr`, `catch-up`, `council`, `file-pr`, `full-send`, `full-stop`, `leaving-pr-comments`, `modernize` |
| [backnotprop/pstack](https://github.com/backnotprop/pstack) | `architect`, `blast-radius`, `correct`, `create-verification-skill`, `maintain-verification-skill`, `tdd`, `technical-writing`, `typescript-best-practices`, `unslop` |
| [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | `modern-web-guidance` |
| [mattpocock/skills](https://github.com/mattpocock/skills) and [itsyasirkhandev/skills](https://github.com/itsyasirkhandev/skills) | `writing-for-subagents` |
| [IncomeStreamSurfer/brightdata-scraper-studio-skill](https://github.com/IncomeStreamSurfer/brightdata-scraper-studio-skill) | `brightdata` |

## Verify counts

Run these commands from the repository root to verify the counts listed in this file:

```sh
ls -1 skills | wc -l
find skills/modern-web-guidance/guides -type f -name "*.md" | wc -l
```
