# Business Requirements Analysis v2 — Quality Intelligence Platform (Decisions Locked)

This document supersedes the first-pass analysis. It locks the product decisions resolved by the founder, sharpens the requirements that remained soft, and provides engineering-handoff artifacts for the MVP build sequence.

Source BRD: `../brd.md`
Decisions: `decisions.md`
Companion specs: `confidence-benchmark-spec.md`, `pricing.md`, `mcp-tool-contracts.md`

---

## A. Locked Decisions (one-line confirmations)

| # | Decision | Status |
|---|---|---|
| 1 | Strategic bet = Living Software Knowledge Model | Locked |
| 2 | MVP wedge = requirements analysis + model + MCP | Locked |
| 3 | Buyer = QA/Eng leadership; daily user = SDET | Locked |
| 4 | ICP = mid-sized (50–500 eng) Jira/GitHub orgs with QA function | Locked |
| 5 | Pricing = subscription + usage allowance (3 tiers) | Locked in shape; numbers in `pricing.md` |
| 6 | MVP scope = 9-step core loop | Locked |
| 7 | Model schema = typed, evidence-linked graph with named entities + edges | Locked |
| 8 | Agent write = observations only, never direct mutation | Locked |
| 9 | One score at MVP (Requirements Quality, 5 components) | Locked |
| 10 | Human review state machine: candidate → reviewed → accepted/rejected/edited → approved | Locked |
| 11 | Jira = read-only import; GitHub = post-MVP; CI/CD = generic ingest | Locked |
| 12 | Tenancy = workspace-isolated, multi-tenant data model from day one | Locked |
| 13 | Data stack = Postgres + S3/MinIO + OpenSearch (incl. vectors) | Locked |
| 14 | Security claim = conservative; no SOC2 claim at MVP | Locked |
| 15 | Model versioning = snapshot per build; approved = immutable | Locked |
| 16 | Release readiness = AI drafts, human approves; missing = unknown | Locked |
| 17 | MVP reports = 6 named | Locked |
| 18 | Eval benchmark = 50–100 labelled examples, defined targets | Locked in principle; methodology in `confidence-benchmark-spec.md` |

---

## B. Executive Summary

The Quality Intelligence Platform (QIP) is a source-grounded quality model platform for humans and AI agents. It ingests software-quality artifacts into Collections, builds a typed, evidence-linked Living Software Knowledge Model of the system under test, generates trustworthy Quality Signals (one composite score at MVP), and exposes the model through MCP and REST so AI agents can read it and submit observations — but never mutate it. The defensible wedge is the model and its evidence-grounding, not the AI summaries.

Strategic bet (locked): Whoever owns the canonical, agent-readable quality model of the system under test owns the agentic testing era. Document intelligence, scoring, and test recommendations are feeders, not the product.

---

## C. MVP — The Spine

### MVP product promise (verbatim, for marketing + onboarding)
Upload your software quality artifacts. We will build a source-grounded model of your system, surface the quality issues, generate test ideas you can trust, and let your AI agents work from the same model — safely.

### The nine-step core loop (this is the entire MVP)

1. Create a Collection.
2. Upload requirements / spec / API docs (PDF, Markdown, OpenAPI, plain text).
3. Extract and index content.
4. Compute Requirements Quality Score with cited spans.
5. Generate Risks + suggested Test Scenarios (cited).
6. Build the Software Knowledge Model from selected documents.
7. Query the model in the UI and via MCP / REST.
8. Allow agents to submit Observations into the human review queue.
9. Generate a basic Story Readiness verdict and Release Readiness draft.

### Explicitly not MVP

Two-way Jira; GitHub PR analysis; CI/CD gates; multi-framework test code generation; flaky test analysis; defect prediction; visual graph editor; compliance evidence packs; billing system; multi-score scoring system.

### Naming
User-facing label: "System Model" (with "powered by your Living Knowledge Graph" as the marketing scaffolding). Internal docs continue to use "Living Software Knowledge Model".

---

## D. Functional Requirements (deltas from v1)

Bold ID = changed from v1; italic ID = newly added.

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| **FR-005** | The system shall compute a Requirements Quality Score consisting of five subscores — Clarity, Completeness, Testability, Ambiguity, Evidence Coverage — and a composite. | Must | One score, five named subscores. |
| **FR-006** | The system shall display each subscore and composite with a textual explanation citing source span(s) by `document_id, chunk_id, (start,end)`. | Must | Citation contract. |
| **FR-007** | The system shall display every AI-generated artifact with a confidence value and apply the four-band UI policy (≥0.75 show, 0.60–0.74 caution, <0.60 low-confidence label, <0.40 suppress unless "show all"). | Must | See `confidence-benchmark-spec.md`. |
| **FR-010** | The system shall construct a Software Knowledge Model from selected documents using the graph schema in §E.1. | Must | Schema locked. |
| **FR-011** | The system shall snapshot the entire model on every build and on every approved promotion; approved snapshots shall be immutable. | Must | Snapshot, not granular diff. |
| **FR-014** | The system shall queue every agent write (Observation, candidate Risk, suggested TestScenario) into the review queue defined by the artifact state machine in §E.2; agents shall never directly mutate approved nodes or edges. | Must | Locked. |
| *FR-031* | The system shall enforce a per-artifact state machine: candidate → reviewed → accepted, rejected, or edited → approved. Transitions shall require a user with appropriate scope and shall be audit-logged. | Must | Locked policy made explicit. |
| *FR-032* | The system shall expose authentication via OIDC/SSO at MVP for Team and Enterprise tiers; password auth permitted only for Starter trial. | Must | Buyer expectation. |
| *FR-033* | The system shall enforce hard workspace isolation on every Postgres query (workspace_id filter) and every OpenSearch query (per-workspace index or routing). No cross-workspace queries shall be possible from any user-facing or agent-facing API. | Must | Tenancy hard rule. |
| *FR-034* | The system shall meter the following events: `document_parsed`, `score_generated`, `scenario_generated`, `risk_generated`, `model_build_run`, `agent_invocation`, `observation_submitted`. | Must | Required for usage-allowance pricing. |
| *FR-035* | The system shall ingest CI test results via a single endpoint accepting JUnit XML payloads; arbitrary JSON variants are post-MVP. | Should | Narrowed from initial decision. |
| *FR-036* | The system shall provide a security-controls one-pager and per-tenant audit log export at MVP (no SOC2 claim). | Must | Buyer-side gate. |
| *FR-037* | The system shall expose a Model Health Report containing: total entities by type, low-confidence node count, stale-citation node count, orphan-edge count, last-build status, and pending Observation count. | Must | Health was named but undefined in v1. |
| **FR-019** | The system shall import Jira issues (read-only): epics, stories, descriptions, acceptance criteria, comments, labels, and status. Suggested comment text may be drafted but not auto-posted. | Should | Locked. |
| **FR-025** | Deferred in favor of FR-035 (JUnit-only at MVP). | — | — |
| **FR-026** | Removed from MVP — no framework-specific code generation. | Won't | Locked. |

All v1 functional requirements not listed above remain in force unchanged.

---

## E. Locked Schemas and State Machines

### E.1 Software Knowledge Model — graph schema

**Entity types:** `Capability`, `Feature`, `Behavior`, `BusinessRule`, `AcceptanceCriterion`, `Risk`, `TestScenario`, `Evidence`.

**Edge types:** `decomposes_into`, `governed_by`, `validated_by`, `threatened_by`, `evidenced_by`, `derived_from`.

**Required fields on every node:**

```json
{
  "id": "uuid",
  "type": "Feature",
  "name": "string",
  "description": "string",
  "confidence": 0.0,
  "status": "candidate|reviewed|accepted|rejected|edited|approved|deprecated",
  "source_chunk_ids": ["chunk_id..."],
  "created_by": "human|agent|system",
  "created_by_actor_id": "user_or_agent_id",
  "created_at": "ISO-8601",
  "model_id": "uuid",
  "model_version": "v1"
}
```

**Required fields on every edge:** same envelope plus `from_id`, `to_id`.

**Schema-level invariants (enforce in code, not docs):**

- Every node and edge MUST have at least one `source_chunk_id` OR be created by a human and marked `created_by: "human"`.
- Approved nodes/edges cannot be modified; mutation creates a new version.
- Evidence nodes are the only nodes allowed to be created by webhook ingestion (test results, defects) without human review, but they cannot be auto-marked approved.

### E.2 Artifact state machine

```
                ┌──────────────┐
                │  candidate   │  ← AI/agent/system creates here
                └──────┬───────┘
                       │  human opens review
                       ▼
                ┌──────────────┐
                │   reviewed   │
                └──┬───┬───┬───┘
            edited│   │rejected│accepted
                  ▼   ▼   ▼
              ┌──────────────┐
              │  approved    │  ← immutable; new changes fork a new version
              └──────────────┘
```

Transitions require a user with appropriate scope and are audit-logged.

### E.3 Agent scopes (MVP)

| Scope | Allows |
|---|---|
| `documents.read` | Read parsed documents and chunks within authorized Collections |
| `model.read` | Read model nodes/edges/citations |
| `signals.read` | Read scores, risks, readiness verdicts |
| `tests.suggest` | Invoke test scenario generation (output is candidate) |
| `observations.write` | Submit Observation to review queue |
| `risks.suggest` | Submit candidate Risk to review queue |

No scope grants direct mutation of approved nodes/edges, model deletion, release-readiness approval, or user/role management.

### E.4 RBAC roles (MVP)

| Role | Capabilities |
|---|---|
| Admin | Workspace config, users, agent identities, audit export |
| Quality Lead | Manage Collections, approve model versions, review observations, sign release packs |
| QA Engineer / SDET | Upload, score, generate, dispute, edit candidate artifacts, propose approvals |
| Product Owner | Read scores/risks, accept clarifications, comment |
| Developer | Read model + signals + tests; submit Evidence |
| Viewer | Read-only |
| Agent | Scoped subset of read/suggest/observe (see E.3) |

### E.5 Metering events

`document_parsed`, `score_generated`, `scenario_generated`, `risk_generated`, `model_build_run`, `agent_invocation`, `observation_submitted` — each emitted to a metering table with `workspace_id`, `actor_type`, `actor_id`, `cost_units`, `model_version`, `timestamp`.

---

## F. Items Still Requiring Sharpening

### F.1 Pricing — numbers required
Tier shape is locked. Dollar amounts, allowance levels, and overage policy are now defined in `pricing.md`.

### F.2 Confidence source
The four-band UI policy is locked; the formula that produces the confidence number is defined in `confidence-benchmark-spec.md`.

### F.3 Benchmark methodology
Size and targets are locked; the labelling process, inter-rater agreement target, and CI integration are defined in `confidence-benchmark-spec.md`.

### F.4 CI ingestion narrowed
JUnit XML only at MVP (FR-035). Webhook is JUnit-over-HTTP, not a separate format. Arbitrary JSON deferred to Phase 2.

### F.5 Buyer-facing polish in scope
Two MVP UI tiers: SDET tools (functional) and leadership reports (polished). Release Readiness pack, Model Health Report, and Agent Activity Report must be sales-demo quality from day one.

---

## G. Updated Risks

| # | Risk | Status |
|---|---|---|
| R1 (scope creep) | Retired — scope locked. |
| R3 (schema undefined) | Retired — schema in §E.1. |
| R5 (buyer unclear) | Retired — leadership. |
| R2 (hallucination) | Open — mitigated by confidence formula and citation contract. |
| R6 (demoware scoring) | Open — mitigated by labelled benchmark and CI regression gates. |
| R10 (MCP slow to mature) | Open — REST parity hedges. |
| R12 (feedback loop unbuilt) | Open — dispute capture exists; downstream tuning loop is not yet specified. |
| R13 (new) | Buyer-side trust gap — leadership will ask "is this SOC2?". Mitigation: security one-pager (FR-036) + per-tenant audit export at MVP; SOC2 path committed in Phase 2. |
| R14 (new) | OpenSearch vector performance at scale (~500M vectors per large org). Mitigation: validate at 10M-vector benchmark; have Qdrant fallback. |
| R15 (new) | Agent observation queue overflow. Mitigation: per-agent rate limits, auto-reject below-confidence, queue-age SLA with auto-decay. |
| R16 (new) | Citation drift when documents re-uploaded. Mitigation: stable chunk hashing; stale-citation surface in Model Health Report. |
| R17 (new) | State-machine sprawl across five UI surfaces. Mitigation: one shared review-queue component reused everywhere. |

---

## H. Acceptance Criteria for MVP Spine

```
# FR-031: Artifact state machine
Given a TestScenario in status "candidate"
When a QA Engineer marks it "accepted"
Then the scenario transitions to "reviewed" with state "accepted"
And the audit log records the user, timestamp, and prior status
And only Quality Leads (or higher) shall be able to transition "accepted" -> "approved"
And once "approved" the scenario is immutable; edits create a new candidate forked from it

# FR-014 + E.3: Agents cannot mutate approved state
Given an agent with scope observations.write
When the agent invokes any endpoint that would alter an approved model node
Then the system shall return 403 with error code agent.scope.insufficient
And the audit log shall record the attempted action

# FR-033: Tenancy isolation
Given a user in workspace_A
When the user invokes any API or MCP tool
Then no row, chunk, vector, or model node belonging to workspace_B shall appear in the response
And tenant isolation shall be enforced server-side (no client-only filtering)

# FR-007: Confidence policy
Given an AI-generated artifact with confidence 0.55
When it is rendered in the default UI view
Then it shall display the "low confidence" badge
And shall remain visible (above the 0.40 suppression threshold)
And the user shall be able to click "explain confidence" to see the contributing factors

# FR-035: CI test result ingestion
Given a workspace with an active ingestion endpoint
When a JUnit XML payload is POSTed to /collections/{id}/test-results
Then the system shall create Evidence nodes for each test case, linked to TestScenario nodes by name match where possible
And unmatched results shall be stored as candidate Evidence with no edge
And duplicates (same run_id + test_id) shall be idempotent
```

---

## I. Build Sequence (8-week MVP target)

### Epic A (weeks 1–3): Ingest + Score + Cite
Document upload → parse → chunk → index → Requirements Quality Score with cited spans → dispute capture → eval-set harness in CI against FR-005/FR-006.

**Demo milestone:** SDET uploads a PDF, sees flagged ambiguities with source spans, disputes one, dispute appears in admin view.

Builds: `ingest-svc`, `score-svc`, Postgres + S3 + OpenSearch, eval-set runner.

### Epic B (weeks 3–6): Model + MCP + Observation Queue
Knowledge Model builder (E.1 schema) → model UI (list/table form, not graph viz) → MCP server (E.3 scopes) → Observation queue + review UI → audit log surface.

**Demo milestone:** Quality Lead builds a model; Claude Desktop reads the model via MCP and suggests tests; Quality Lead sees the suggestions in the review queue and approves one.

Builds: `model-build-svc`, `mcp-svc`, `observation-svc`, shared review-queue UI component.

### Epic C (weeks 6–8): Readiness + Reports + Buyer-Facing Polish
Story Readiness verdict → Release Readiness draft (with "missing = unknown" enforcement) → Model Health Report → Agent Activity Report → security one-pager.

**Demo milestone:** Eng Manager generates a Release Readiness pack, approves section by section, exports PDF; metrics dashboard shows agent acceptance rate.

Builds: `readiness-svc`, report templates, exporters, leadership UI tier.

### Cross-cutting (continuous)
RBAC + workspace isolation + audit log + metering events + observability dashboards. Required from week 1.

---

## J. Open Items Before Code Begins

1. JSON Schema file for the Knowledge Model (§E.1 is locked structurally; commit a schema file before model-build code).
2. Prompt template registry design (FR-013 audit requires `prompt_template_id`; spec needed for where templates live, how they are versioned, and how rollback works).
3. First 10 design-partner targets (pricing assumes discounted cohort; identifying actual companies runs in parallel with Epic A).
