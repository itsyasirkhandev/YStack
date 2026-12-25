# Dispatch mechanics

The subagent-specific branch of [`writing-for-subagents`](SKILL.md): what changes when you hand work across a fresh context boundary (cold-start handoffs, write ownership, return contracts, and dispatch cuts). Everything else about writing the brief lives in `SKILL.md`.

## Cold-start self-containment

A subagent starts with zero parent chat history. Any phrase that points back at the parent thread ("fix what we discussed", "match the plan above", "use the same pattern") is a broken pointer.

Inline only facts that live nowhere on disk:

- **The goal and constraints**: what success looks like, what is out of scope, and any non-obvious decision the user already locked in.
- **Concrete anchors**: exact file paths, symbol names, commit SHAs, base branches, or the full diff/patch when reviewing unpushed work in an isolated checkout.
- **Confirmed facts**: already-reproduced errors, verified test commands, or dead ends already ruled out, so the subagent does not pay to rediscover them.

Point to files on disk rather than pasting them. Read-only lookups belong to the environment; conversation state belongs in the brief.

## Ownership and write isolation

Every subagent brief names its **mode** and **owned scope** explicitly:

- **Read-only roles** (researchers, auditors, reviewers): state clearly that the subagent inspects and reports without modifying files.
- **Writers**: list the exact files, directories, or modules the subagent owns, and name any shared files (barrel exports, lockfiles, central routers) it leaves to the coordinator.
- **Parallel writers**: assign disjoint file ownership, or dispatch each writer in its own isolated worktree or branch. Two writers touching the same file in a shared workspace turn parallel speed into merge damage.

## Return contract

A subagent's reply lands directly in the coordinator's context window. Without a return contract, a diligent child dumps raw tool output and full file listings into the parent thread.

State three things at the end of the brief:

1. **Output shape**: the exact structure to return (for example, verdict + cited `file:line` findings, or files changed + verification commands and results).
2. **Evidence bar**: what counts as proof (a command output, an observed failure before a fix, a line citation) versus an unverified guess.
3. **Length discipline**: ask for distilled conclusions and exact paths rather than pasted transcripts or file dumps. Keep full logs in a scratch file if the coordinator might inspect them later.

## Splitting cuts

The dispatch cuts beyond splitting by sequence (which lives in `SKILL.md`):

- **Stay inline** when a task is a quick targeted lookup, a small single-file edit, or tightly coupled work where explaining the context costs more than doing the step.
- **Fan out by independence** when N files, modules, bugs, or review angles share no write state. Give each child one narrow slice and a shared return contract so the coordinator can merge results cleanly.
- **Split by role (author versus verifier)** when fresh eyes catch blind spots. Hand a reviewer or verifier the original brief, acceptance criteria, and real diff without the author's step-by-step rationalization, so it verifies the artifact rather than agreeing with the narrative.
- **Re-checks**: launch a fresh reviewer with the original brief, prior findings, and current diff rather than asking the author to grade its own fixes.
