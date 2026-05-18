# MCP Tool Contracts — Quality Intelligence Platform

Engineering-ready request/response contracts for the MCP surface defined in `brd-v2.md` §E.3. Drop-in for Epic B implementation.

---

## 1. Common Conventions

### 1.1 Authentication
Every tool call carries an agent bearer token (issued per `AgentIdentity`, scoped, revocable, expirable). Token validated server-side; scope check happens **before** any retrieval. Scope failures return `403` with `error.code = "agent.scope.insufficient"`.

### 1.2 Tenancy
The token resolves to exactly one `workspace_id`. Every tool implicitly filters by that workspace; no `workspace_id` parameter is ever accepted from the client.

### 1.3 Confidence + Citations
Every output that includes AI-generated content carries `confidence` (composite) and `confidence_components`, plus `citations[]` with stable `document_id` and `chunk_id` references. Tools that cannot meet the citation contract MUST return `error.code = "agent.insufficient_context"` rather than fabricate.

### 1.4 Error Envelope (all tools)

```json
{
  "error": {
    "code": "agent.scope.insufficient | agent.insufficient_context | agent.rate_limited | resource.not_found | validation.failed | tenant.isolation_violation",
    "message": "human-readable",
    "details": { "...": "..." }
  }
}
```

### 1.5 Rate Limits (MVP)
- Per-token: 60 invocations / minute, 5,000 / hour (overridable per agent).
- Per-workspace: see pricing tier allowances (Starter 1,000/mo, Team 50,000/mo).
- 429 returns `agent.rate_limited` with `retry_after_seconds`.

### 1.6 Idempotency
Write tools accept an optional `Idempotency-Key` header; duplicate keys within 24 hours return the original response.

### 1.7 Audit Logging (mandatory)
Every call writes an `AuditLog` row containing `actor_type=agent`, `actor_id`, `tool_name`, `prompt_template_id`, `model_version`, `input_hash`, `output_hash`, `latency_ms`, `cost_units`, `timestamp`.

---

## 2. Tool Contracts

### 2.1 `search_documents`

**Scope required:** `documents.read`

**Purpose:** Hybrid keyword + semantic search across documents in Collections the agent is authorized to read.

**Request:**

```json
{
  "query": "refund eligibility window",
  "collection_ids": ["col_123"],
  "filters": {
    "kind": ["requirements", "openapi"],
    "tags": ["v2", "checkout"],
    "min_score": 0.0
  },
  "top_k": 10,
  "include": ["snippets", "scores"]
}
```

**Response:**

```json
{
  "results": [
    {
      "document_id": "doc_456",
      "collection_id": "col_123",
      "kind": "requirements",
      "title": "Refund Policy v2.docx",
      "snippets": [
        {
          "chunk_id": "chunk_789",
          "text": "Refunds may be requested within 30 days...",
          "span": { "start": 1240, "end": 1318 },
          "similarity": 0.83
        }
      ],
      "scores": {
        "requirements_quality": {
          "composite": 0.72,
          "confidence": 0.81
        }
      }
    }
  ],
  "next_cursor": null
}
```

**Errors:** `validation.failed` on `top_k > 50`; `resource.not_found` if any `collection_id` is unreadable to this agent.

---

### 2.2 `get_collection`

**Scope required:** `documents.read`

**Purpose:** Metadata + summary for a Collection.

**Request:**

```json
{ "collection_id": "col_123" }
```

**Response:**

```json
{
  "collection_id": "col_123",
  "name": "Payments Platform",
  "description": "Source of truth for payments-related quality artifacts.",
  "document_count": 87,
  "model_id": "mdl_999",
  "model_version": "v4",
  "model_status": "approved",
  "tags": ["payments", "core"],
  "created_at": "2026-01-15T12:00:00Z",
  "last_indexed_at": "2026-05-17T09:31:00Z"
}
```

---

### 2.3 `get_model`

**Scope required:** `model.read`

**Purpose:** Full Knowledge Model snapshot (or specified version).

**Request:**

```json
{
  "model_id": "mdl_999",
  "version": "v4",
  "entity_types": null,
  "include_edges": true,
  "include_unapproved": false
}
```

**Response:**

```json
{
  "model_id": "mdl_999",
  "version": "v4",
  "schema_version": "1.0",
  "status": "approved",
  "stats": {
    "entity_count": 142,
    "edge_count": 318,
    "low_confidence_entity_count": 7,
    "stale_citation_entity_count": 0
  },
  "entities": [
    {
      "id": "ent_001",
      "type": "Capability",
      "name": "Refund Processing",
      "description": "System allows eligible users to request refunds.",
      "confidence": 0.92,
      "confidence_components": {
        "retrieval_coverage": 0.95,
        "citation_density": 0.88,
        "model_self_reported": 0.95
      },
      "status": "approved",
      "source_chunk_ids": ["chunk_123", "chunk_456"],
      "created_by": "human",
      "model_version": "v4"
    }
  ],
  "edges": [
    {
      "id": "edg_001",
      "type": "decomposes_into",
      "from_id": "ent_001",
      "to_id": "ent_002",
      "confidence": 0.88,
      "status": "approved",
      "source_chunk_ids": ["chunk_123"],
      "model_version": "v4"
    }
  ]
}
```

**Errors:** `resource.not_found` if model or version doesn't exist; `agent.scope.insufficient` if agent lacks `model.read`.

---

### 2.4 `get_entity`

**Scope required:** `model.read`

**Purpose:** Single entity with full citation payload (resolved snippets, not just chunk ids).

**Request:**

```json
{ "model_id": "mdl_999", "entity_id": "ent_001", "resolve_citations": true }
```

**Response:**

```json
{
  "entity": { "...": "same shape as in get_model" },
  "citations": [
    {
      "chunk_id": "chunk_123",
      "document_id": "doc_456",
      "document_title": "Refund Policy v2.docx",
      "text": "Refunds may be requested within 30 days of purchase.",
      "span": { "start": 1240, "end": 1294 }
    }
  ],
  "incoming_edges": [],
  "outgoing_edges": []
}
```

---

### 2.5 `get_quality_signals`

**Scope required:** `signals.read`

**Purpose:** Aggregated signals for a scope (Collection, Feature, Release).

**Request:**

```json
{
  "scope": "collection",
  "scope_id": "col_123",
  "signal_types": ["requirements_quality", "risks", "readiness"]
}
```

**Response:**

```json
{
  "scope": "collection",
  "scope_id": "col_123",
  "signals": {
    "requirements_quality": {
      "composite_avg": 0.74,
      "distribution": { "strong": 38, "usable": 41, "needs_clarification": 12, "not_ready": 4 },
      "low_confidence_share": 0.06
    },
    "risks": {
      "approved_count": 8,
      "candidate_count": 3,
      "by_severity": { "high": 2, "medium": 5, "low": 4 }
    },
    "readiness": {
      "verdict": "ready_with_concerns",
      "reasons": [
        { "code": "missing_evidence", "detail": "3 stories lack execution evidence" }
      ],
      "confidence": 0.71
    }
  }
}
```

---

### 2.6 `suggest_tests`

**Scope required:** `tests.suggest`

**Purpose:** Generate candidate test scenarios for a requirement or model entity. All output is `candidate` status — never auto-applied.

**Request:**

```json
{
  "target": {
    "type": "model_entity",
    "id": "ent_002"
  },
  "categories": ["positive", "negative", "boundary"],
  "max_per_category": 3,
  "context_collection_id": "col_123"
}
```

**Response:**

```json
{
  "scenarios": [
    {
      "scenario_id": "sce_tmp_001",
      "category": "negative",
      "title": "Refund request after eligibility window",
      "preconditions": ["user purchased item > 30 days ago"],
      "steps": [
        "User opens order history",
        "User clicks Request Refund",
        "System checks eligibility window"
      ],
      "expected": "Refund is rejected with reason: outside window",
      "confidence": 0.78,
      "confidence_components": {
        "retrieval_coverage": 0.80,
        "citation_density": 0.85,
        "model_self_reported": 0.65
      },
      "citations": [
        {
          "chunk_id": "chunk_123",
          "document_id": "doc_456",
          "span": { "start": 1240, "end": 1294 }
        }
      ],
      "status": "candidate"
    }
  ],
  "insufficient_context_for": []
}
```

If any requested category cannot be grounded, it appears in `insufficient_context_for` rather than being fabricated. If no category can be grounded, the whole call returns `error.code = "agent.insufficient_context"`.

**Side effect:** scenarios are persisted as `status=candidate` with `created_by=agent`; they appear in the human review queue. The response includes their persisted IDs for follow-up.

---

### 2.7 `write_observation`

**Scope required:** `observations.write`

**Purpose:** Submit an Observation (agent's finding, hypothesis, evidence claim) into the human review queue. The model is not mutated.

**Request:**

```json
{
  "model_id": "mdl_999",
  "kind": "risk_candidate",
  "target_entity_id": "ent_002",
  "payload": {
    "title": "Refund flow lacks retry on payment gateway timeout",
    "description": "Observed during exploratory testing: gateway timeout returns generic error; no retry attempted.",
    "severity": "medium",
    "proposed_changes": null
  },
  "source_chunk_ids": ["chunk_789"],
  "external_evidence_uri": "s3://...",
  "confidence": 0.70
}
```

**Response (202 Accepted):**

```json
{
  "observation_id": "obs_001",
  "status": "pending",
  "queued_at": "2026-05-18T14:22:00Z",
  "review_queue_position": 4,
  "expected_review_sla_hours": 24
}
```

**Errors:**

- `validation.failed` if `source_chunk_ids` is empty and `kind` requires grounding.
- `agent.rate_limited` if agent has more than 50 pending observations in queue.
- Critically: never `200 OK` with model mutation. The only contract is "queued."

---

### 2.8 `list_observations`

**Scope required:** `observations.write` (agents can read their own submissions)

**Purpose:** Let the agent check the status of its prior submissions. This loop is what lets agents learn from feedback.

**Request:**

```json
{
  "since": "2026-05-15T00:00:00Z",
  "statuses": ["pending", "accepted", "rejected"]
}
```

**Response:**

```json
{
  "observations": [
    {
      "observation_id": "obs_001",
      "status": "accepted",
      "decided_by_user_id": "usr_55",
      "decided_at": "2026-05-17T09:00:00Z",
      "applied_changes": {
        "new_entity_ids": ["ent_141"],
        "new_edge_ids": ["edg_412"]
      }
    }
  ]
}
```

---

## 3. Explicitly Not Exposed via MCP

| Operation | Why excluded |
|---|---|
| `delete_*` of any kind | Humans only |
| Direct mutation of approved nodes/edges | E.2 state machine — observations only |
| Release readiness approval | Humans only |
| User / role / agent identity management | Admin only, not agent |
| Cross-workspace queries | Tenancy hard rule |
| Raw embedding access | Out-of-scope at MVP |
| Prompt template inspection | Sensitive; admin-only via REST |

---

## 4. REST Parity

Every MCP tool has a 1:1 REST equivalent under `/api/v1/agent/*` with identical auth (bearer token), identical scopes, identical responses. REST exists so the platform is not bet entirely on MCP adoption.

| MCP tool | REST endpoint |
|---|---|
| `search_documents` | `POST /api/v1/agent/search` |
| `get_collection` | `GET /api/v1/agent/collections/{id}` |
| `get_model` | `GET /api/v1/agent/models/{id}` |
| `get_entity` | `GET /api/v1/agent/models/{id}/entities/{eid}` |
| `get_quality_signals` | `GET /api/v1/agent/signals?scope=...&scope_id=...` |
| `suggest_tests` | `POST /api/v1/agent/suggest-tests` |
| `write_observation` | `POST /api/v1/agent/models/{id}/observations` |
| `list_observations` | `GET /api/v1/agent/observations` |

---

## 5. Acceptance Criteria (Epic B drop-in)

```
# Scope enforcement
Given an agent with scope set [documents.read, signals.read]
When the agent invokes suggest_tests
Then the call returns 403 with error.code = "agent.scope.insufficient"
And an AuditLog row is written with the attempted action

# Cross-workspace isolation
Given an agent token bound to workspace_A
When the agent invokes get_model on a model_id that belongs to workspace_B
Then the call returns 403 with error.code = "tenant.isolation_violation"
And no information about workspace_B is leaked in the error body

# Citation contract
Given suggest_tests is called and no retrieved chunk has cosine_similarity >= 0.75 to the target
When the tool would otherwise generate output
Then the tool returns error.code = "agent.insufficient_context"
And no scenarios are persisted

# Observation queueing
Given an agent submits write_observation with valid payload and source_chunk_ids
When the call completes
Then the observation exists with status = "pending"
And the underlying KnowledgeModel is unchanged
And the observation appears in the human review queue for the workspace within 5 seconds

# Idempotency
Given an agent submits write_observation with Idempotency-Key K
When the agent retries the same key within 24 hours
Then the second call returns the original observation_id and status
And no duplicate row is created

# Audit completeness
Given any MCP tool is invoked
When the call completes (success or error)
Then an AuditLog row exists within 1 second containing actor_id, tool_name, prompt_template_id, model_version, input_hash, output_hash, latency_ms, timestamp
```

---

## 6. Definition of Done

- All eight tools live on staging, callable from Claude Desktop and Cursor.
- Scope enforcement verified with negative tests for every scope.
- Tenancy isolation verified with cross-workspace negative tests.
- Citation contract verified — no tool can return output without resolvable citations.
- Audit log completeness verified — 100% of calls produce a row.
- REST parity endpoints live with identical contracts.
- Public-facing tool documentation drafted (since this is the wedge — buyer-side asset).
