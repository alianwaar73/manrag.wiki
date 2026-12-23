# manrag project wiki

`manrag` is an offline Rust CLI for exploring the Linux manuals installed on your machine. Its first target is a Lenovo ThinkPad X240 running Ubuntu. The project wiki tracks what we are building, how it works and what we have verified.

**M1 merged in [PR #1](https://github.com/alianwaar73/manrag/pull/1).** [Ranked search](https://github.com/alianwaar73/manrag/wiki/M1-Implementation-Plan#m17-ranked-search-and-evaluation) works offline using an index built from the manuals installed on your machine. [manrag 0.1.0](https://github.com/alianwaar73/manrag/releases/tag/v0.1.0) is available as a GitHub pre-release.

## Start here

| If you want to… | Open |
| --- | --- |
| Explore the seven M1 steps | [M1 implementation plan](https://github.com/alianwaar73/manrag/wiki/M1-Implementation-Plan) |
| Learn how a passage becomes a search result | [How Tantivy fits into manrag](https://github.com/alianwaar73/manrag/wiki/Tantivy) |
| Check retrieval quality and laptop resource use | [M1 evaluation on the ThinkPad X240](https://github.com/alianwaar73/manrag/wiki/Evaluation) |
| Install and try the current CLI | [Project README](https://github.com/alianwaar73/manrag/blob/main/README.md) |

## What works today

`manrag doctor` checks the local manual tools and paths. `manrag page --section 5 passwd` displays a specific installed manual. `manrag find 'network'` searches names and short descriptions using `apropos`.

`manrag index` builds or refreshes the index. `manrag status` inspects the last committed counts and any stale sources. Use `manrag index --rebuild` to replace the whole index from the current manual roots. See [how Tantivy works](https://github.com/alianwaar73/manrag/wiki/Tantivy) and [X240 measurements](https://github.com/alianwaar73/manrag/wiki/Evaluation).

`manrag search 'what does -r do for grep?'` shows ranked excerpts with the manual, section, heading, source path and chunk ID. The existing M1.6 index works without a rebuild.

## Pre-release 0.1.0

The [first pre-release](https://github.com/alianwaar73/manrag/releases/tag/v0.1.0) includes offline retrieval and the [index writer lock fix](https://github.com/alianwaar73/manrag/pull/2). See [installation instructions](https://github.com/alianwaar73/manrag/blob/v0.1.0/README.md#install-manrag-010), the [X240 results](https://github.com/alianwaar73/manrag/wiki/Evaluation#m17-ranked-search-23-december-2026) and [release PR #3](https://github.com/alianwaar73/manrag/pull/3).

The index lives in the user's XDG data directory. Retrieval must work offline without a model, elevated privileges or a background service. The [roadmap](https://github.com/alianwaar73/manrag/blob/main/docs/ROADMAP.md) places optional answer generation in M2.

## Keeping the wiki current

Use **Edit** to change a wiki page and **Preview** to check links and tables. Save with a short edit message. See the [contribution guide](https://github.com/alianwaar73/manrag/blob/main/CONTRIBUTING.md) for the repository workflow.

- When work starts, update the next step here. When an increment passes its checks, tick it on the [plan](https://github.com/alianwaar73/manrag/wiki/M1-Implementation-Plan) and link the commit or pull request.
- When a design choice becomes permanent, record the reasons in [docs/adr](https://github.com/alianwaar73/manrag/tree/main/docs/adr) and link the decision from the relevant page.
- When a benchmark changes a proposed setting, add the measurement to the [evaluation page](https://github.com/alianwaar73/manrag/wiki/Evaluation) and explain the adjustment.

The [architecture](https://github.com/alianwaar73/manrag/blob/main/docs/ARCHITECTURE.md), [first design decision](https://github.com/alianwaar73/manrag/blob/main/docs/adr/0001-rust-bm25-first.md) and [M1 task](https://github.com/alianwaar73/manrag/blob/main/docs/CODEX_TASK_01.md) describe the constraints behind the plan.
