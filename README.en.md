# Local Experience KB — Skeleton

[中文](README.md) | English

> **Translation notice**: This English README is AI-assisted. My English is limited.
> The Chinese docs are authoritative; if anything conflicts, the Chinese version wins.
> Corrections and PRs are welcome.

A local-first **experience memory skeleton** for AI agents: knowledge is searchable,
experience is accounted for, refuted experience still warns you, and writes to the
main library require a human decision.

This repository is **design and specification**, not a runnable product. The reference
implementation and the DSH adapter live in separate repositories.

> **Status: early skeleton.** Only the DSH adapter exists today. MCP is implemented;
> a second host implementation is still missing. It is not production-ready and has
> no real-world usage metrics yet.

> **Current primary host:** the official DSH desktop app `0.3.0-rc.1`, through
> `dsh-plugin-local-kb`. The skeleton itself stays host-agnostic.

## Three roles, kept separate

| Role | What it is | Who owns it |
|---|---|---|
| **Skeleton** (this repo) | concepts, data format, decision contracts, consistency checklist | this design |
| **Host** | the place it actually runs: UI, write control, final authority | the host |
| **MVP** | the smallest implementation that proves the skeleton runs | reference implementation |

The point is not "yet another knowledge-base app". It is a skeleton another host can
implement: follow the spec and behavior aligns; ignore it and you just have documents.

## What it solves

Three common failures:

1. The same mistake is repeated — chat history exists, but it is not usable next time.
2. Only "correct" answers are remembered — retrieval returns positive samples, but
   nobody tells you that a path failed before.
3. Writing is easy, curation is not — automatic writes turn the library into a dump.

The skeleton's answer:

- **Knowledge blocks**: addressable, reusable conclusions, one file per block.
- **Experience blocks**: a ledger (`used` / `succeeded` / `recurrence` / `notes`),
  explicit boundaries (when it does *not* hold), and a lifecycle
  (candidate → main → refuted → warning).
- **Refutation channel**: refuted experience is not deleted; it shows up only when
  you are about to apply something similar.
- **Human admission**: AI records usage and proposes changes with reasons; a human
  casts the deciding vote.

## Core invariants

- The main library is written only by a human decision. AI may propose, not decide.
- Refuted experience is kept as a warning, not silently deleted.
- Reading is tiered: L1 index → L2 titles + summaries → L3 full bodies (max 3).
- Local-first: Markdown is the source of truth; SQLite is a rebuildable index.
- Host-specific behavior belongs to the host, not to the core data model.

## Repositories

| Repo | What it is |
|---|---|
| [local-experience-kb](https://github.com/youyang145/local-experience-kb) | this skeleton: design, spec, consistency checklist |
| [local-experience-kb-mvp](https://github.com/youyang145/local-experience-kb-mvp) | runnable reference implementation (Apache-2.0) |
| [dsh-plugin-local-kb](https://github.com/youyang145/dsh-plugin-local-kb) | DSH adapter: 7 tools, per-turn index, widget, MCP (Apache-2.0) |

## Quick start

Requirements: Node.js **>= 22.13.0**.

```bash
git clone https://github.com/youyang145/local-experience-kb-mvp
cd local-experience-kb-mvp
npm test        # 66 library tests
npm run serve   # local panel on http://127.0.0.1:7788
```

For DeepSeek Harness:

```bash
dsh plugin --profile <profile> add github:youyang145/dsh-plugin-local-kb --ignore-workspace-root-check
```

Then fully exit and restart DSH. The plugin exposes 7 host tools and the widget; the
MCP endpoint exposes 6 tools.

## Current versions

| Layer | Version | What it aligns with |
|---|---|---|
| Skeleton spec | `spec-v1.2` | MCP tool contract `specVersion: 1.2` |
| Reference implementation | `v0.8.0` | 66 library tests |
| DSH plugin | `v0.20.1` | 7 tools + per-turn index + official desktop K + `/kb-refresh` |

## Boundaries

- **Not a RAG replacement**: it manages experience, not document QA.
- **Not fully automatic**: without human admission, the library rots.
- **Not a large-scale system**: single user, small library, local-first.
- **Chinese-first**: the normative docs are currently Chinese; this English README
  is an entry point, not a second source of truth.
- **Platform note**: tested mainly on Windows with DSH; macOS/Linux are not verified.
- **No real-world metrics yet**: only synthetic retrieval benchmarks, no claim of
  effectiveness in production.

## Where to read next

The English README stops here. The normative documents are Chinese:

- [Design philosophy](docs/设计哲学.md)
- [Experience block spec](docs/经验块规格.md)
- [Consistency checklist](docs/一致性清单.md)
- [Core vs. extensions](docs/核心与扩展.md)
- [MCP tool contract](docs/spec/mcp-tool-contract.md)

If you only want the shortest path: read the three links above, then run the MVP tests.
If you want to build a second host, open an issue first — that is the most useful
contribution this project needs right now.

## License

- Code: Apache-2.0.
- Documents in this repository: CC BY 4.0.
