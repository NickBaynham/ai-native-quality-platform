# Quality Intelligence Platform

A source-grounded quality model platform for humans and AI agents. The platform ingests software-quality artifacts (requirements, specs, OpenAPI docs, test plans, results, defects), builds a typed, evidence-linked **System Model** of the software under test, generates trustworthy quality signals (scores, risks, suggested tests, readiness drafts), and exposes the model through MCP and REST so AI agents can read it and submit observations — but never directly mutate approved state.

**Strategic bet:** the defensible wedge is the Living Software Knowledge Model, not the AI summaries that feed it.

## Status

Pre-code. The repository currently contains business requirements, locked product decisions, companion specs, and an implementation plan. The MVP target is 4–6 months with a 2-engineer team. See [planning/PLAN.md](planning/PLAN.md) for sequencing and sizing.

## Repository structure

```
.
├── README.md                                  this file
├── Claude.md                                  project-level instructions for Claude (locked decisions)
├── planning/
│   └── PLAN.md                                MVP implementation plan with phases, sizing, fallbacks
└── business-requirements/
    ├── brd.md                                 raw source business requirements
    └── analysis/
        ├── brd-v2.md                          decisions-locked BRD (controlling MVP document)
        ├── decisions.md                       resolved product decisions
        ├── confidence-benchmark-spec.md       confidence formula and benchmark methodology
        ├── pricing.md                         tier pricing with allowance numbers
        └── mcp-tool-contracts.md              MCP and REST contracts for agent access
```

When [brd.md](business-requirements/brd.md) and [brd-v2.md](business-requirements/analysis/brd-v2.md) disagree, v2 wins.

## Canonical documents

| Document | Purpose |
|---|---|
| [Claude.md](Claude.md) | Locked decisions and source-of-truth pointers for future Claude sessions |
| [business-requirements/analysis/brd-v2.md](business-requirements/analysis/brd-v2.md) | MVP scope, functional requirement deltas, schemas, state machines |
| [business-requirements/analysis/decisions.md](business-requirements/analysis/decisions.md) | The 20 resolved product decisions |
| [business-requirements/analysis/confidence-benchmark-spec.md](business-requirements/analysis/confidence-benchmark-spec.md) | Confidence formula and labelled-benchmark methodology |
| [business-requirements/analysis/mcp-tool-contracts.md](business-requirements/analysis/mcp-tool-contracts.md) | Eight MCP tools and REST parity contracts |
| [business-requirements/analysis/pricing.md](business-requirements/analysis/pricing.md) | Starter / Team / Enterprise tier pricing |
| [planning/PLAN.md](planning/PLAN.md) | Phase-by-phase MVP plan with sizing and fallbacks |

## MVP at a glance

The MVP is a nine-step core loop:

1. Create a Collection.
2. Upload requirements, spec, or API documents (Markdown, plain text, OpenAPI, PDF).
3. Extract and index content.
4. Compute a Requirements Quality Score with cited spans.
5. Generate risks and suggested test scenarios (cited).
6. Build a System Model from selected documents.
7. Query the model in the UI and via MCP / REST.
8. Allow agents to submit Observations into a human review queue.
9. Generate a basic Story Readiness verdict and Release Readiness draft.

Anything outside this loop is deferred. See [planning/PLAN.md](planning/PLAN.md) for the deferral list.

## Build sequence

| Phase | Focus | Target |
|---|---|---|
| Phase 0 | Pre-code decisions, scaffolding, benchmark labelling kickoff | 1–2 weeks |
| Phase 1 | Ingest, score, cite (with minimal UI) | 6–7 weeks |
| Phase 2 | Benchmark wire-up and trust gates | 1 week |
| Phase 3 | System Model construction | 5–6 weeks |
| Phase 4 | Review queue and human approval | 3 weeks |
| Phase 5 | MCP and REST agent surface | 3 weeks |
| Phase 6 | Readiness and buyer-facing reports | 3 weeks |
| Phase 7 | Launch hardening | 2 weeks |
| Phase 8 | Pricing and launch readiness | 1 week |

Day-1 cross-cutting concerns (workspace isolation, RBAC, audit log, cost telemetry, observability) and the Prompt Engineering and Benchmark Labelling tracks run continuously alongside the phases.

## Locked decisions (the short list)

These are non-negotiable when generating code or designs. Full context in [Claude.md](Claude.md).

- Living Software Knowledge Model is the wedge.
- Agents never mutate approved state — they submit Observations to a human review queue.
- Artifact state machine: `candidate → reviewed → accepted | rejected | edited → approved`. Approved is immutable.
- Missing evidence is "unknown", never "passing".
- Workspace isolation is hard. Every query filters by `workspace_id`.
- One score at MVP: Requirements Quality Score with five subscores.
- AI outputs must cite sources or refuse — no fabrication.
- MVP wedge = requirements analysis + System Model + MCP. Two-way Jira, GitHub PR analysis, CI/CD gates, multi-framework test codegen, billing — all post-MVP.

## Stack (locked)

- **Backend:** Python with `pdm` package management
- **Frontend:** Next.js + TypeScript (recommended)
- **Database:** PostgreSQL (canonical source of truth)
- **Object storage:** S3 in cloud, MinIO locally via docker compose
- **Search and vector retrieval:** OpenSearch
- **LLM:** Anthropic SDK with prompt caching
- **Local development:** docker compose for Postgres, OpenSearch, MinIO

Per project convention, all databases and system tools run on docker locally. No virtualenvs inside containers.
