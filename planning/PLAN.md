# Quality Intelligence Platform MVP Plan

This plan converts the v2 BRD into implementation-oriented TODOs. The controlling document is `business-requirements/analysis/brd-v2.md`. The locked decisions in `Claude.md` (graph schema, agent write-back policy, confidence formula, missing=unknown, workspace isolation) override anything in this plan.

## Planning Assumptions

- **Team size:** 2 engineers + Claude as co-pilot. Solo founder timelines roughly double; 4-engineer teams roughly halve.
- **Timeline target:** 4–6 months to MVP cut line.
- **MVP definition:** a trustable workflow, not a feature-complete QA platform.

## T-Shirt Sizing Legend

- **XS** — less than 1 day
- **S** — 1–3 days
- **M** — 3–7 days
- **L** — 1–2 weeks
- **XL** — more than 2 weeks

## Planning Guardrails

- [ ] Treat `business-requirements/analysis/brd-v2.md` as the controlling MVP document. (XS, ongoing)
- [ ] Replace or clarify the broad inheritance rule: "All v1 functional requirements not listed above remain in force unchanged." (S)
- [ ] Keep the first release inside the nine-step MVP spine: create collection, upload docs, extract/index, score, generate risks/tests, build model, query via UI/MCP/REST, queue agent observations, generate readiness drafts. (ongoing)
- [ ] Defer anything outside that spine unless it directly strengthens trust, citation quality, agent safety, or buyer-facing readiness. (ongoing)
- [ ] Define "MVP complete" as a trustable workflow, not a feature-complete QA platform. (ongoing)

---

## Phase 0: Pre-Code Decisions

These must be resolved before Phase 1 code begins.

### Schema and state
- [ ] Commit a JSON Schema for the System Model. (M)
- [ ] Define legal state transitions for generated artifacts in a table. (S)
- [ ] Decide whether artifact workflow should be one field or split into `review_status` (candidate, in_review, approved, rejected, deprecated) and `decision` (accepted, edited, rejected, none). Recommend one field at MVP. (XS)

### Prompts and citations
- [ ] Specify prompt template registry design: storage, versioning, rollback, `prompt_template_id` audit linkage. (M)
- [ ] Define stable chunk identity: document hash, chunk hash, span offsets, stale-citation detection rule. (S)

### Ingestion choices
- [ ] Select initial supported ingestion formats:
  - Must: Markdown, plain text, OpenAPI, **PDF** (promoted; ~80% of real QA docs arrive as PDF)
  - Defer: DOCX, screenshots, logs, broad arbitrary artifacts
  (M total across formats)
- [ ] Define OpenAPI chunking unit. Recommend: one chunk per operation + one per schema component, with cross-references via `derived_from` edges. (S)

### Engineering scaffolding
- [ ] Make targets for setup, lint, test, build, run, plus `make compose-up` / `make compose-down`. Per parent CLAUDE.md. (S)
- [ ] docker-compose stack with Postgres, OpenSearch, MinIO. (S)
- [ ] Choose frontend stack. Recommend Next.js + TypeScript (matches likely SaaS deployment via Vercel/App Runner and aligns with Anthropic SDK examples). (XS)
- [ ] Initialize CHANGELOG.md and TODO.md scaffolding. (XS)
- [ ] Confirm `pdm` is the Python package manager and that no virtualenv is used inside containers (per parent CLAUDE.md). (XS)

### GTM (parallel, non-blocking)
- [ ] Identify the first 10 design-partner targets and qualification criteria. Runs in parallel; does not block Phase 1 code. (M)

---

## Day-1 Cross-Cutting Track (continuous from Phase 1 onward)

These items are not a "phase." They run alongside every feature phase from week 1. Phase 7 ("Launch Hardening") only contains the launch-gate work that depends on these being in place.

- [ ] Enforce `workspace_id` filtering on every Postgres query. (S, then ongoing)
- [ ] Enforce OpenSearch isolation through per-workspace indexes or routing. (S, then ongoing)
- [ ] Add a cross-workspace negative test for every user-facing and agent-facing API as it lands. (XS per feature, ongoing)
- [ ] Audit log row for every state transition and every AI call: actor, prompt_template_id, model_version, input_hash, output_hash, latency, cost_units, timestamp. (S, then ongoing)
- [ ] Cost telemetry — every metered event records measured `cost_units` (USD micro-units), not estimates. (S, then ongoing)
- [ ] Metering events from FR-034: `document_parsed`, `score_generated`, `scenario_generated`, `risk_generated`, `model_build_run`, `agent_invocation`, `observation_submitted`. (S)
- [ ] OIDC/SSO for Team and Enterprise auth. Required before first paid Team customer. (M)
- [ ] Password auth path for Starter trials only. (S)
- [ ] RBAC roles: Admin, Quality Lead, QA Engineer / SDET, Product Owner, Developer, Viewer, Agent. (M)
- [ ] Audit log export per tenant (CSV/JSON; SIEM export at Enterprise). (S)
- [ ] Observability dashboards for ingestion failures, scoring latency, retrieval quality, model build failures, MCP errors, queue age, metering volume. Grow incrementally as features land. (ongoing)

---

## Continuous: Prompt Engineering Track

Prompts are the product for every AI feature. Each major template requires 3–10 iterations against the benchmark before it ships.

- [ ] Author and iterate scoring prompt (Requirements Quality Score). (L, parallel to Phase 1)
- [ ] Author and iterate risk-generation prompt. (M, parallel to Phase 1)
- [ ] Author and iterate test-scenario suggestion prompt. (M, parallel to Phase 1)
- [ ] Author and iterate System Model extraction prompts (entities + edges). (XL, parallel to Phase 3 — see U1)
- [ ] Author and iterate release narrative drafting prompt. (M, parallel to Phase 6)
- [ ] Embed-prompt caching by hash for confidence's `retrieval_coverage` component. (S)
- [ ] Every prompt change runs against the train benchmark in PR; held-out only at nightly. (S)

---

## Continuous: Benchmark Labelling Track

Starts in Phase 0, parallel to setup. Must produce labels before scoring code is testable.

- [ ] Create private benchmark repo or dataset location. (XS)
- [ ] Procure two independent labellers (founder + one external QA contractor). (S, calendar-bound)
- [ ] Label 100 examples: 60 train/calibration, 40 held-out. (L of human time, ~16 hours)
- [ ] Track labels: clear/unclear, complete/incomplete, testable/not testable, ambiguous/not ambiguous, expected test categories, expected clarifying questions. (within the labelling effort)
- [ ] Compute Cohen's kappa per label. Iterate label definitions until kappa ≥ 0.60 per label. (M; expect 2–3 calibration rounds)
- [ ] Freeze held-out set after kappa target is met. (XS)
- [ ] Refresh train set quarterly; refresh held-out annually unless drift detected. (ongoing)

---

## Phase 1: Ingest, Score, Cite

Target: 6–7 weeks.

End-of-phase demo: an SDET uploads a PDF, sees a table of requirements with score chips and cited spans, opens one to view the explanation, and files a dispute. The demo includes a minimal UI surface — Phase 1 is not API-only.

### Foundation
- [ ] LLM client wired to the Anthropic SDK with prompt caching enabled. Per parent CLAUDE.md and the `claude-api` skill. (S)
- [ ] Database migration tooling (Alembic recommended). All schema changes from this point forward go through migrations. (S)
- [ ] Secrets management — `.env.example` checked in plus an actual loader (env vars locally, AWS Secrets Manager or 1Password for deployed envs). (S)
- [ ] Workspace, collection, document, chunk, artifact, Score, ScoreExplanation, and Dispute tables with `workspace_id` on every tenant-owned row. (M)
- [ ] Object storage (S3/MinIO) for raw uploaded files with signed URLs. (S)
- [ ] Background job queue (Celery, RQ, Dramatiq, or Arq — pick one; keep boring). (S)

### Parsing
- [ ] Parse Markdown and plain text into normalized document chunks. (S)
- [ ] Parse PDFs via `pypdf` or `unstructured`; chunk at heading boundaries. (M)
- [ ] Parse OpenAPI documents into normalized chunks per the Phase 0 chunking decision. (M)
- [ ] Add stable chunk hashes and source span offsets. (S)

### Indexing
- [ ] Index chunks in OpenSearch with keyword and vector search. (M)
- [ ] Validate vector retrieval scaling against a 10M-vector benchmark (mitigates R14). (S, before Phase 3)

### Scoring + confidence
- [ ] Implement Requirements Quality Score with five subscores: clarity, completeness, testability, ambiguity, evidence coverage. (L)
- [ ] Require every score explanation to cite `document_id`, `chunk_id`, and `(start,end)` span. (S, enforced in code)
- [ ] Return `insufficient_context` instead of generating unsupported output. (S)
- [ ] Implement confidence components: retrieval coverage, citation density, model self-reported. (M)
- [ ] Apply confidence UI policy bands ≥0.75 / 0.60–0.74 / <0.60 / <0.40. (S)
- [ ] Cache prompt embeddings by hash (24h TTL). (S)

### Minimal UI
- [ ] Table-of-requirements view with score chip per row. (M)
- [ ] Citation popover showing source document, chunk, and span text. (S)
- [ ] Confidence band rendered as a badge (none / caution / low-confidence / suppressed-by-default toggle). (S)
- [ ] Dispute button and dialog for filing a correction. (S)

### Feedback
- [ ] Build dispute capture for scores and findings (backend; UI is covered in Minimal UI). (S)

### Suggested week-by-week ordering

1. **Week 1:** LLM client + secrets + migrations + Foundation tables + object storage + queue.
2. **Week 2:** Markdown/text parsing + chunking + stable chunk hashes + OpenSearch keyword index.
3. **Week 3:** PDF + OpenAPI parsing + OpenSearch vector index + embed caching.
4. **Week 4:** Scoring service skeleton (prompt → LLM call → parse → persist) with citations enforced.
5. **Week 5:** Confidence components and UI policy bands.
6. **Week 6:** Minimal scoring UI + dispute capture + vector scaling benchmark.
7. **Week 7 (buffer):** End-of-phase demo dry run; absorbs prompt-iteration overruns.

The Prompt Engineering Track runs alongside weeks 3–6.

---

## Phase 2: Benchmark Wire-Up and Trust Gates

Target: 1 week (labelling already happened in the continuous track above).

- [ ] Wire train-set evaluation into PR checks for prompt, retrieval, or confidence changes. (M)
- [ ] Wire held-out evaluation into nightly runs with dashboard reporting. (M)
- [ ] Red-line CI gate: PRs that drop any headline metric by more than 5% block merge. (S)
- [ ] Gate all score-related release claims on benchmark results — externally and in sales material. (XS, policy)
- [ ] Build a small System Model smoke eval for use during Phase 3: entity-extraction sanity, edge validity, citation resolution, no unsupported approved entities. (S)
- [ ] Publish internal Brier-score and per-component calibration plots. (XS)
- [ ] Draft external one-page "How we measure quality" doc for sales. (S)

---

## Phase 3: System Model

Target: 5–6 weeks (extended from naive 3 — see U1 in feasibility report).

### Schema and invariants
- [ ] Implement typed nodes: Capability, Feature, Behavior, BusinessRule, AcceptanceCriterion, Risk, TestScenario, Evidence. (M)
- [ ] Implement typed edges: `decomposes_into`, `governed_by`, `validated_by`, `threatened_by`, `evidenced_by`, `derived_from`. (M)
- [ ] Enforce schema invariants in code:
  - every non-human node/edge has source chunks
  - approved nodes/edges are immutable
  - edits fork a new candidate version
  - webhook-created Evidence cannot be auto-approved
  (M)

### Construction
- [ ] LLM-driven extraction pipeline for nodes and edges from selected documents. **Highest-risk unsolved problem.** Allocate dedicated prompt iteration time; do not ship until the model smoke eval is green. (XL, parallel to model-extraction prompt engineering above)
- [ ] Idempotent rebuild from the same document set. (S)

### Versioning
- [ ] Store snapshot-based model versions with `model_version`, `schema_version`, `source_document_hashes`, `created_at`, `created_by`, `status`. (M)
- [ ] Make approved snapshots immutable. (S)

### UI
- [ ] Build list/table model UI before any graph visualization. (M)
- [ ] Entity-detail view with resolved citations. (S)
- [ ] Pagination/filters on `get_model` and `list entities` before large graph export becomes expensive. Define "large" as >500 nodes. (S)

### Model Health
- [ ] Model Health Report fields: entity counts by type, low-confidence node count, stale-citation node count, orphan-edge count, last-build status, pending observation count. (M)

---

## Phase 4: Review Queue and Human Approval

Target: 3 weeks.

### Shared component
- [ ] Build one shared review-queue component reused for risks, test scenarios, model entities, model edges, agent observations, release narrative sections. (L)

### Transitions and audit
- [ ] Enforce role-based transitions:
  - SDET can propose, edit, dispute, and accept candidates
  - Quality Lead can approve model versions and release packs
  - Agent cannot approve or directly mutate approved state
  (M)
- [ ] Audit every transition with actor, prior state, new state, timestamp, reason or comment. (S)

### Queue controls
- [ ] Filter by artifact type, confidence band, source collection, age, assigned reviewer. (M)
- [ ] Bulk actions on safe transitions (e.g., reject all below 0.4 confidence). (S)
- [ ] Keyboard shortcuts for high-volume reviewers. (S)

### Overload safeguards
- [ ] Per-agent pending limit (default 50). (S)
- [ ] Rate limits per agent token. (S)
- [ ] Low-confidence auto-suppression option. (S)
- [ ] Queue-age indicators and stale-item escalation. (S)

### User research checkpoint
- [ ] **SDET user-research session** with at least 2 representative SDETs using the queue end-to-end. Gate Phase 5 on satisfactory findings. (S)

---

## Phase 5: MCP and REST Agent Surface

Target: 3 weeks.

### Identity and scope
- [ ] Agent identities with scoped, revocable, expirable bearer tokens. (M)
- [ ] Token issuance/rotation/revocation admin UI. (S)
- [ ] Resolve `workspace_id` from token only; never accept it from the client. (XS, enforced)
- [ ] Enforce scope checks before retrieval, not after. (S)

### MCP tools
- [ ] Implement MCP tools per `business-requirements/analysis/mcp-tool-contracts.md`:
  - `search_documents`, `get_collection`, `get_model`, `get_entity`, `get_quality_signals`, `suggest_tests`, `write_observation`, `list_observations`
  (L total)
- [ ] Implement REST parity under `/api/v1/agent/*`. (M)

### Contracts
- [ ] Require confidence and citations on every AI-generated response. (S, enforced)
- [ ] Return `agent.insufficient_context` when citation contract cannot be met. (XS, enforced)
- [ ] Idempotency for write tools with 24-hour duplicate window. (S)

### Validation
- [ ] Validate tools end-to-end from Claude Desktop. (S)
- [ ] Validate tools from a second MCP-capable client (Cursor recommended). (S)
- [ ] Negative-test suite for every scope. (S)
- [ ] Cross-workspace isolation negative tests for every MCP tool. (S)

---

## Phase 6: Readiness and Buyer-Facing Reports

Target: 3 weeks.

### Readiness
- [ ] Story Readiness verdicts (Ready, Ready with concerns, Not ready, Needs clarification, Unknown). (M)
- [ ] Basic Release Readiness draft. (M)
- [ ] Enforce "missing evidence = unknown" in readiness logic. (S, enforced)
- [ ] Require human approval for every section of release readiness. (S)
- [ ] Immutable release decisions with approver identity, timestamp, evidence snapshot. (S)

### MVP reports
- [ ] Collection Quality Dashboard. (M)
- [ ] Requirements Quality Report. (M)
- [ ] Story Readiness Report. (S)
- [ ] Model Health Report (already built in Phase 3; integrate here). (XS)
- [ ] Agent Activity Report (calls, acceptance rate, scope usage). (S)
- [ ] Basic Release Readiness Draft. (already covered above)

### Polish
- [ ] Leadership reports at sales-demo polish. Bring in design help if available. (L)
- [ ] SDET tools stay functional with workflow-clarity polish only. (M)
- [ ] PDF export only after report content is stable. (M)

---

## Phase 7: Launch Hardening

Cross-cutting security and tenancy work is already running continuously (see "Day-1 Cross-Cutting Track"). This phase contains only the launch-gate work that depends on those being in place.

Target: 2 weeks.

- [ ] External penetration test or focused security review. (L, calendar-bound on vendor)
- [ ] Prompt-injection regression suite against uploaded-document attack patterns. (M)
- [ ] Publish security-controls one-pager (no SOC2 claim — per locked decision). (S)
- [ ] Final observability dashboard pass: every metric named in the Cross-Cutting Track is live and alarmed. (S)
- [ ] Backup/restore drill for Postgres and S3/MinIO. (S)
- [ ] Documented incident response runbook. (S)

---

## Phase 8: Pricing and Launch Readiness

Target: 1 week (instrumentation already in place via Day-1 Cross-Cutting Track).

- [ ] Validate pricing cost assumptions against real usage traces from design partners. Compare `cost_units` telemetry to `pricing.md` estimates. (M)
- [ ] Keep read access available even when usage allowance is exhausted; pause generation only. (S, enforced)
- [ ] Implement Starter hard caps. (S)
- [ ] Implement Team soft warnings at 80% and admin-confirmed overage policy. (M)
- [ ] Defer full billing automation if needed, but do not defer usage metering (metering is already in Cross-Cutting). (policy)
- [ ] Draft design-partner agreement: discounted Team price, feedback expectations, case study option, benchmark contribution terms. (S)

---

## Suggested MVP Cut Line

Ship the first MVP when all of the following are true:

- [ ] A user can upload a small requirements set and get cited quality findings.
- [ ] A user can generate cited risks and test scenarios.
- [ ] A user can build a System Model from selected documents.
- [ ] Approved model snapshots are immutable.
- [ ] An agent can read the model through MCP and REST.
- [ ] An agent can submit an observation, and the model remains unchanged until human review.
- [ ] The review queue can approve at least one generated artifact end to end.
- [ ] Tenant isolation negative tests pass.
- [ ] Audit logs exist for user and agent actions.
- [ ] Metering events are recorded with measured `cost_units`.
- [ ] Benchmark results meet shipping targets in `confidence-benchmark-spec.md`.
- [ ] A leadership user can view a Model Health Report and basic Release Readiness draft.
- [ ] At least one SDET user-research session has validated the daily workflow.

---

## Fallback Decisions

What triggers a redesign vs. a slip vs. a cut. Decisions are made by the founder; this section is the pre-committed framework.

| Trigger | Severity | Default action |
|---|---|---|
| Benchmark headline metric < MVP target on held-out | High | Slip launch; iterate prompts and retrieval against train set only |
| Cohen's kappa < 0.50 on any label after 3 calibration rounds | High | Tighten the label definition; do not ship that flag type until kappa ≥ 0.60 |
| OpenSearch vector recall < 0.75 at 10M-vector benchmark | High | Redesign — swap in Qdrant before Phase 3; mitigates R14 |
| LLM-driven model construction precision < 50% on smoke eval | Critical | Slip Phase 3; consider whether the wedge survives without high-precision extraction |
| LLM cost per action > 2× `pricing.md` estimate | High | Cut features or tighten allowances; do not raise prices without buyer signal |
| Design-partner pilot reveals SDETs reject the review queue UX | High | Cut Phase 5 scope; iterate Phase 4 until acceptance, then resume |
| Prompt-injection regression finds an active exploit path | Critical | Block launch; fix before any external traffic |
| `workspace_id` isolation negative test fails after a feature lands | Critical | Roll back that feature; do not patch forward |

---

## Explicit Deferrals

- [ ] Two-way Jira sync.
- [ ] GitHub PR analysis.
- [ ] Full CI/CD gates.
- [ ] Multi-framework test code generation.
- [ ] Flaky test analysis.
- [ ] Defect prediction.
- [ ] Visual graph editor.
- [ ] Compliance evidence packs.
- [ ] Full billing system before first design partners.
- [ ] Multi-score scoring system beyond Requirements Quality Score.
- [ ] Broad arbitrary JSON ingestion.
- [ ] Raw embedding access through MCP.
- [ ] DOCX, screenshots, logs ingestion.
