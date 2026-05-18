# Quality Intelligence Platform — Project Instructions for Claude

This file extends `../CLAUDE.md` with project-specific context. The parent file's rules (pdm, Make commands, docker compose locally, no emojis, no virtualenvs in containers, root-cause-before-fix, etc.) still apply.

## What this project is

The Quality Intelligence Platform (QIP) is a source-grounded quality model platform for humans and AI agents. It ingests software-quality artifacts, builds a typed Living Software Knowledge Model of the system under test, generates evidence-backed Quality Signals, and exposes the model through MCP and REST so AI agents can read it and submit observations.

User-facing label for the model is **"System Model"**. Internal docs say "Living Software Knowledge Model".

## Source of truth (read these before generating code)

- `business-requirements/brd.md` — raw source business requirements
- `business-requirements/analysis/brd-v2.md` — decisions-locked BRD (MVP scope, FR deltas, schemas, state machines)
- `business-requirements/analysis/decisions.md` — resolved product decisions
- `business-requirements/analysis/confidence-benchmark-spec.md` — confidence formula and benchmark methodology
- `business-requirements/analysis/pricing.md` — tier pricing with allowances
- `business-requirements/analysis/mcp-tool-contracts.md` — MCP and REST tool contracts

When the BRD and the v2 BRD disagree, **v2 wins** — it captures the locked decisions.

## Locked product decisions Claude must respect

These are non-negotiable when generating code or designs. Re-litigate only with explicit user direction.

1. **Strategic bet:** Living Software Knowledge Model is the wedge. Document intelligence, scoring, and test generation are feeders, not the product.
2. **Graph schema:** entities are `Capability`, `Feature`, `Behavior`, `BusinessRule`, `AcceptanceCriterion`, `Risk`, `TestScenario`, `Evidence`. Edges are `decomposes_into`, `governed_by`, `validated_by`, `threatened_by`, `evidenced_by`, `derived_from`. Every node and edge carries `source_chunk_ids[]` or is explicitly `created_by: "human"`.
3. **Agents never mutate approved state.** Agents submit Observations to a human review queue. Direct mutation of approved nodes/edges, deletion, or release-readiness approval is human-only.
4. **Artifact state machine:** `candidate → reviewed → accepted | rejected | edited → approved`. Approved is immutable; mutation creates a new version.
5. **Missing evidence is "unknown", never "passing".** Critical trust rule in release readiness.
6. **Workspace isolation is hard.** Every Postgres query filters by `workspace_id`; every OpenSearch query is per-workspace index or routing. No cross-workspace queries from any user-facing or agent-facing API.
7. **One score at MVP:** Requirements Quality Score with five subscores (Clarity, Completeness, Testability, Ambiguity, Evidence Coverage). Do not add more scores without explicit direction.
8. **Confidence formula:** `0.50*retrieval_coverage + 0.30*citation_density + 0.20*model_self_reported`. UI bands at 0.75 / 0.60 / 0.40.
9. **AI outputs must cite sources or refuse.** If no retrieved chunk has cosine similarity ≥ 0.75 to the prompt, return `insufficient_context`. Do not fabricate.
10. **MVP wedge = requirements analysis + model + MCP.** Two-way Jira, GitHub PR analysis, CI/CD gates, multi-framework test code generation, flaky/defect prediction, billing — all post-MVP.

## Build sequence

MVP target is 8 weeks across three epics. Run cross-cutting (RBAC + workspace isolation + audit log + metering + observability) continuously from week 1.

- **Epic A (weeks 1–3):** Ingest + Score + Cite. Services: `ingest-svc`, `score-svc`.
- **Epic B (weeks 3–6):** Model + MCP + Observation Queue. Services: `model-build-svc`, `mcp-svc`, `observation-svc`.
- **Epic C (weeks 6–8):** Readiness + Reports + buyer-facing polish. Services: `readiness-svc`.

## Tech stack (locked)

| Need | System |
|---|---|
| Core relational state | PostgreSQL |
| Raw file storage | S3 or MinIO (MinIO locally via docker compose) |
| Search + vector retrieval | OpenSearch (start here; Qdrant as fallback if benchmarks fail) |
| Async work | pick one of Celery / RQ / Dramatiq / Arq — keep it boring |
| LLM orchestration state | PostgreSQL |
| Audit logs | PostgreSQL initially; SIEM export at Enterprise tier |
| Python packaging | pdm (per parent CLAUDE.md) |

Postgres is the canonical source of truth. Do not introduce additional databases without strong justification.

## Required from day one (cross-cutting)

- RBAC enforced server-side at API and MCP layers (never client-only).
- Workspace isolation enforced on every query.
- Audit log row for every AI call and every agent invocation: actor, prompt_template_id, model_version, input_hash, output_hash, latency_ms, cost_units, timestamp.
- Metering events: `document_parsed`, `score_generated`, `scenario_generated`, `risk_generated`, `model_build_run`, `agent_invocation`, `observation_submitted`.
- Prompt template registry with versioning (templates must be referenceable by ID for audit).
- Citation-resolution check: every cited `chunk_id` resolves to a live DocumentChunk.

## Local development expectations

Per parent CLAUDE.md:
- Provide `Makefile` targets for setup, lint, test, build, run, and `make compose-up` / `make compose-down`.
- Databases (Postgres, OpenSearch, MinIO) run via docker compose locally.
- Use latest stable APIs and libraries.
- Maintain `CHANGELOG.md` and `TODO.md` as features land.

## What not to build

- Two-way Jira sync (read-only import only at MVP).
- GitHub PR analysis at MVP.
- CI/CD quality gates (only JUnit XML ingestion at MVP).
- Multi-framework test code generation.
- Flaky test analysis, defect prediction.
- Visual graph editor (list/table model UI is sufficient).
- Multi-tenant billing system.
- Compliance evidence packs.
- More than one score type.

## Open items still requiring spec before code

1. JSON Schema file for the Knowledge Model (the graph is structurally locked; commit a schema file before model-build code).
2. Prompt template registry design (versioning, rollback, audit).
3. First 10 design-partner targets (parallel GTM work, not engineering).
