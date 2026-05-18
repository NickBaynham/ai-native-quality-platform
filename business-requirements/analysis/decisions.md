# Resolved Decisions for the Quality Intelligence Platform

These decisions resolve the open questions raised in the first-pass analysis and lock the product direction for MVP planning. They are the authoritative source for `brd-v2.md` and the companion specs.

---

## 1. Strategic Bet

**Decision:**
The primary strategic bet is:

> The Living Software Knowledge Model as the canonical, agent-readable quality intelligence layer for software teams.

Requirements scoring, document intelligence, test recommendations, and release readiness all feed this model. They are supporting capabilities, not the core product.

**Why:**
If the product is merely "AI summarizes QA documents," it is too easy to copy. The defensible wedge is owning the structured, evidence-backed model of the system under test.

---

## 2. Primary Wedge

**Decision:**
The MVP wedge is:

> Source-grounded requirements analysis + living model + MCP access for agents.

The MVP must prove that a team can upload requirements, build a quality model, ask questions of that model, generate test ideas, and allow agents to interact with it safely.

**Not the wedge yet:**

- Full release management
- Full test management replacement
- Defect prediction
- Multi-framework test code generation
- Enterprise compliance packs

---

## 3. Economic Buyer

**Decision:**
The economic buyer is:

> Director/VP of QA, Head of Engineering, or Engineering Manager responsible for release quality.

The daily user is:

> QA Engineer / SDET.

So the product is:

- Built for SDETs
- Sold to engineering/quality leadership

The SDET needs daily workflow value; leadership needs visibility, readiness, and risk reduction.

---

## 4. Initial ICP

**Decision:**
The initial ideal customer profile:

> Mid-sized software teams with existing QA/SDET staff, active Agile workflows, Jira/GitHub usage, and interest in AI-assisted engineering.

Target:

- 50–500 engineers
- Existing QA/SDET function
- Uses Jira or similar issue tracking
- Has enough documentation/test artifacts to justify intelligence tooling
- Interested in AI agents but not ready to trust unsupervised automation

Avoid tiny startups initially; they often do not have enough QA process pain to pay for this.

---

## 5. Pricing Model

**Decision:**
Hybrid pricing:

> Platform subscription by workspace/org + usage-based AI/agent analysis allowance.

Structure:

| Tier | Best For | Pricing Logic |
|---|---|---|
| Starter | Small QA teams | Fixed monthly fee, limited collections/documents |
| Team | Mid-sized engineering teams | Per seat + document/AI usage allowance |
| Enterprise | Large orgs | Custom pricing, SSO, audit, security controls |

Avoid pricing purely per agent call at first. Include an allowance and charge for overages later.

Concrete numbers: see `pricing.md`.

---

## 6. MVP Scope

**Decision:**
The MVP includes only this core loop:

1. Create a collection.
2. Upload requirements/spec/API docs.
3. Extract and index content.
4. Score requirements for clarity/testability.
5. Generate risks and suggested tests with citations.
6. Build a basic Software Knowledge Model.
7. Query that model through UI and MCP/API.
8. Allow agents to submit observations into a review queue.
9. Generate a basic story/readiness report.

**Cut from MVP:**

- Two-way Jira sync
- Full GitHub integration
- Full CI/CD gates
- Multi-framework code generation
- Flaky test analysis
- Defect prediction
- Visual graph editor
- Compliance reporting
- Billing system

The original scope is a product suite. The MVP must be a sharp spear, not a Swiss Army knife.

---

## 7. Living Software Knowledge Model Schema

**Decision:**
Represent the model as a typed, evidence-linked graph.

### MVP Entity Types

| Entity | Meaning |
|---|---|
| `Capability` | High-level thing the system does |
| `Feature` | Product feature or functional area |
| `Behavior` | Specific observable behavior |
| `BusinessRule` | Rule, constraint, or condition |
| `AcceptanceCriterion` | Verifiable requirement condition |
| `Risk` | Quality, product, technical, or test risk |
| `TestScenario` | Proposed or accepted test scenario |
| `Evidence` | Document excerpt, test result, defect, log, screenshot, etc. |

### MVP Edge Types

| Edge | Meaning |
|---|---|
| `decomposes_into` | Capability contains feature/behavior |
| `governed_by` | Behavior is constrained by business rule |
| `validated_by` | Requirement or behavior is covered by test |
| `threatened_by` | Feature or behavior has a risk |
| `evidenced_by` | Claim is supported by source evidence |
| `derived_from` | Model item came from document chunk or artifact |

### Required Fields Per Node

```json
{
  "id": "entity-id",
  "type": "Feature",
  "name": "Refund Processing",
  "description": "System allows eligible users to request refunds.",
  "confidence": 0.82,
  "status": "draft|reviewed|approved|deprecated",
  "source_chunk_ids": ["chunk-123", "chunk-456"],
  "created_by": "human|agent|system",
  "created_at": "timestamp",
  "model_version": "v1"
}
```

Every node and edge must trace back to source evidence.

---

## 8. Agent Write-Back Policy

**Decision:**
Agents may **not** directly mutate approved model state.

Agents may only submit Observations. An observation is queued for human review before it becomes part of the model.

### Allowed Agent Actions

| Action | Allowed? | Notes |
|---|---|---|
| Search documents | Yes | Scoped read |
| Read model | Yes | Scoped read |
| Suggest tests | Yes | Output must cite evidence |
| Submit observation | Yes | Goes to review queue |
| Create candidate risk | Yes | Pending review |
| Modify approved model node | No | Human approval required |
| Delete model node | No | Human-only |
| Approve release readiness | No | Human-only |

This resolves the conflict between "agentic write-back" and "AI must not overwrite human decisions."

---

## 9. Scoring Strategy

**Decision:**
MVP has one primary score: **Requirements Quality Score**.

### Components

| Component | Meaning |
|---|---|
| Clarity | Is the requirement understandable? |
| Completeness | Are key details missing? |
| Testability | Can QA verify it objectively? |
| Ambiguity | Are there vague or subjective phrases? |
| Evidence Coverage | Is the claim grounded in source material? |

### Thresholds

| Score | Meaning |
|---:|---|
| 0.85–1.00 | Strong |
| 0.70–0.84 | Usable with minor concerns |
| 0.50–0.69 | Needs clarification |
| Below 0.50 | Not ready |

### Confidence Policy

| Confidence | Behavior |
|---:|---|
| ≥ 0.75 | Show normally |
| 0.60–0.74 | Show with caution |
| < 0.60 | Label as low confidence |
| < 0.40 | Suppress from default view unless user asks for all findings |

Formula and source: see `confidence-benchmark-spec.md`.

---

## 10. Human Review Model

**Decision:**
Status model for generated artifacts:

```
candidate → reviewed → accepted | rejected | edited → approved
```

Applies to risks, test scenarios, model entities, agent observations, release narrative sections, and requirement quality findings.

Human approval required before anything becomes official evidence.

---

## 11. Jira Integration

**Decision:** MVP supports read-only Jira import, not two-way sync.

### MVP Capabilities

- Import epics, stories, descriptions, acceptance criteria, comments, status.
- Link Jira issues to collections.
- Analyze story readiness.
- Generate suggested Jira comment text, but do not post automatically.

### Post-MVP

- Push comments to Jira.
- Update labels/status.
- Attach quality reports.
- Sync bidirectionally.

Two-way Jira will eat the schedule and is not the unique product wedge.

---

## 12. GitHub Integration

**Decision:** GitHub is post-MVP, except possibly ingesting GitHub Actions test result artifacts later. MVP does not depend on GitHub PR analysis.

The core hypothesis is not "can we read PRs?" — it is "can we build a useful quality knowledge model?"

---

## 13. CI/CD Integration

**Decision:** MVP has one simple ingestion path — generic test result upload or webhook. No full CI/CD quality gates yet.

Narrowed in `brd-v2.md` FR-035 to JUnit XML only at MVP.

```
POST /collections/{collection_id}/test-results
```

---

## 14. Tenancy Model

**Decision:** Build as single-tenant or workspace-isolated, but design the data model with multi-tenancy from day one.

```
organization_id
workspace_id
collection_id
```

on all core tables from day one.

**Hard rule:** Never mix vector/search indexes across tenants unless tenant isolation is guaranteed at the index or namespace level.

---

## 15. Data Architecture

**Decision:**

| Need | Recommended System |
|---|---|
| Core relational state | PostgreSQL |
| Raw file storage | S3 or MinIO |
| Search | Elasticsearch or OpenSearch |
| Vector retrieval | OpenSearch/Elasticsearch vector search initially |
| Async work | Celery/RQ/Dramatiq/Arq |
| LLM orchestration state | PostgreSQL |
| Audit logs | PostgreSQL initially; export later |

Postgres is the canonical source of truth. Avoid introducing too many specialty databases in MVP.

---

## 16. PII / Security Claim

**Decision:** MVP security position:

> The platform is designed for internal software quality artifacts. Users should avoid uploading regulated personal data unless enterprise data handling controls are enabled.

Do not claim full compliance early.

### MVP Controls

- Authenticated access
- Role-based authorization
- Encrypted transport
- Private object storage
- Audit logging
- Agent scoped tokens
- Tenant/workspace isolation
- Prompt-injection handling for uploaded documents

### Avoid Initially

- "SOC 2 ready"
- "HIPAA compliant"
- "Compliance evidence pack"
- "Enterprise-grade governance"

Unless actually implemented.

---

## 17. Model Versioning

**Decision:** Snapshot-based versioning for MVP.

Each model build records:

```
model_id
model_version
schema_version
source_document_hashes
created_at
created_by
status
```

When the model changes, create a new version. No complex graph diffs in MVP.

### Statuses

```
draft
review_pending
approved
deprecated
```

Approved versions are immutable.

---

## 18. Release Readiness Policy

**Decision:** Release readiness is evidence-based, not AI-declared. The platform may generate a draft readiness report, but a human makes the final decision.

### Verdicts

| Verdict | Meaning |
|---|---|
| Ready | Evidence supports release |
| Ready with accepted risks | Known risks exist but are accepted |
| Not ready | Blocking risks or missing evidence |
| Unknown | Insufficient evidence |

**Business rule:** Missing evidence must be treated as unknown, not passing.

---

## 19. MVP Reports

**Decision:** Only these reports ship first:

1. Collection Quality Dashboard
2. Requirements Quality Report
3. Story Readiness Report
4. Model Health Report
5. Agent Activity Report
6. Basic Release Readiness Draft

Defer:

- Defect prediction report
- Executive dashboard
- Compliance evidence pack
- Automation opportunity report
- Flaky test report

---

## 20. Evaluation Benchmark

**Decision:** Before claiming scoring accuracy, create a small labelled benchmark.

### MVP Benchmark

- 50–100 sample requirements
- Human labels for: clear/unclear, testable/not testable, complete/incomplete, ambiguous/not ambiguous
- Expected suggested questions
- Expected test scenario categories

### Initial Targets

| Metric | Target |
|---|---:|
| Ambiguity flag precision | ≥ 75% |
| Testability issue precision | ≥ 70% |
| Human acceptance of suggested tests | ≥ 60% |
| False positive rate for severe flags | < 20% |

Methodology, kappa target, and CI integration: see `confidence-benchmark-spec.md`.

---

## Final MVP Definition

**Name:** Quality Intelligence Platform — Living Model MVP

**Promise:**

> Upload software quality artifacts, build a source-grounded model of the system under test, generate trustworthy quality signals, and expose that model safely to AI agents.

**Must Prove:** an SDET can:

1. Upload requirements.
2. See quality issues with citations.
3. Generate useful test scenarios.
4. Build a living model.
5. Query that model from the UI.
6. Query that model from an MCP agent.
7. Submit agent observations for human review.
8. Generate a basic readiness summary.

---

## Summary of Resolutions

| Question | Resolution |
|---|---|
| Strategic bet? | Living Software Knowledge Model |
| MVP wedge? | Requirements analysis + model + MCP |
| Buyer? | Engineering/QA leadership |
| Daily user? | QA Engineer / SDET |
| Pricing model? | Subscription + usage allowance |
| Model representation? | Typed evidence-linked graph |
| Can agents write directly? | No, observations only |
| How many scores in MVP? | One primary Requirements Quality Score |
| Jira scope? | Read-only import |
| GitHub scope? | Post-MVP |
| CI/CD scope? | Generic result ingestion only (JUnit XML) |
| Multi-tenant? | Design for it; do not overbuild billing yet |
| PII/compliance? | Conservative internal-docs claim only |
| Release readiness? | AI drafts, human approves |
| Model versioning? | Snapshot versions |
| Benchmark needed? | Yes, 50–100 labelled examples |

The biggest decision: **this is not a QA document summarizer. It is a source-grounded quality model platform for humans and agents.**
