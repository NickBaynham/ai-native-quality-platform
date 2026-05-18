# Confidence Score Specification + Evaluation Benchmark Methodology

This document converts the four-band confidence UI policy (FR-007) from a vibe into a testable contract. Two halves:

- **Part A:** how the system produces a confidence number.
- **Part B:** how we prove the scoring is good enough to ship.

Both are required for Epic A demo. Without them, every "low confidence" badge in the UI is unsupported.

---

## Part A — Confidence Score Definition

### A.1 Scope
A single `confidence` field applies to every AI-generated artifact: Requirements Quality subscores, generated Risks, generated TestScenarios, generated Knowledge Model nodes/edges, and AI-drafted release narrative sections.

### A.2 Formula (locked at MVP)

```
confidence = 0.50 * retrieval_coverage
           + 0.30 * citation_density
           + 0.20 * model_self_reported
```

All three components scaled to `[0.0, 1.0]`. Result rounded to two decimals.

### A.3 Component Definitions

**`retrieval_coverage` — how well the retrieved context covers the question.**

For an AI output produced from retrieved chunks `R = {r₁ … rₙ}` answering a prompt `P`:

```
retrieval_coverage =
    (number of retrieved chunks with cosine_similarity(chunk, prompt) ≥ 0.75) / n
    clipped to [0, 1]
```

If `n = 0` (no retrieved chunks), `retrieval_coverage = 0` and the system MUST refuse to generate (return `insufficient_context`). It must not fabricate.

**`citation_density` — how much of the output is actually grounded.**

For an output of `T` tokens that cites `C` distinct source chunks across `S` cited spans:

```
citation_density = min(1.0, (S / max(1, T / 80)))
```

Roughly one citation per 80 output tokens scores 1.0. Sparse citations score below 1.0 proportionally. Zero citations score 0.0.

**`model_self_reported` — the LLM's own confidence.**

The generation prompt asks the model to emit a `self_confidence` field in `[0.0, 1.0]` along with its output. Least trustworthy of the three (LLM calibration is poor), which is why it carries only 20% weight.

### A.4 UI Policy (FR-007)

| Confidence | UI behavior |
|---|---|
| ≥ 0.75 | Show normally |
| 0.60 – 0.74 | Show with "caution" badge |
| < 0.60 | Show with "low confidence" badge |
| < 0.40 | Suppress from default view; visible only when user selects "show all findings" |

### A.5 Explainability (required for FR-007)
Every artifact exposes, on demand, the three component values that produced its composite confidence:

```json
{
  "confidence": 0.68,
  "confidence_components": {
    "retrieval_coverage": 0.80,
    "citation_density": 0.55,
    "model_self_reported": 0.65
  },
  "confidence_band": "caution"
}
```

The "explain confidence" affordance in the UI renders these values plus a one-sentence interpretation:

> Retrieval was strong (0.80), but the generated text cites few source spans (0.55). The model itself reported moderate confidence (0.65).

### A.6 Recalibration
Weights `(0.50, 0.30, 0.20)` are MVP defaults. After each monthly benchmark run (§B.6), recompute optimal weights by fitting a logistic regression of `human_label_correct` against the three components on the eval set. Do not ship a new weighting unless the change improves Brier score by at least 0.02 on the held-out fold. Weight changes are versioned (`confidence_model_version`) and logged.

### A.7 What This Formula Deliberately Does Not Do
- It does not attempt to model semantic correctness of the answer (that is what the benchmark is for).
- It does not penalize for prompt-injection risk (separate security control).
- It does not weight by document recency (Phase 2).

---

## Part B — Evaluation Benchmark Methodology

### B.1 Purpose
A small, well-labelled benchmark that lets us:

- Validate the Requirements Quality Score is more accurate than a coin flip.
- Calibrate the confidence formula.
- Detect regressions when prompts or models change.
- Make defensible claims to leadership buyers.

### B.2 Benchmark Size (MVP)

| Set | Examples | Use |
|---|---|---|
| Train / calibration | 60 | Prompt tuning, weight fitting |
| Held-out test | 40 | Headline metrics, regression detection |
| Total | 100 | — |

Hold-out is frozen for the life of v1; no prompt is tuned against it. Train-set rotation is allowed quarterly.

### B.3 Source Material
- 50% real-world requirements drawn from public sources (open-source product specs, OpenAPI repos, public RFPs).
- 30% synthetic but realistic (LLM-generated with explicit ambiguity injections, human-vetted).
- 20% adversarial (deliberately ambiguous, deliberately untestable, deliberately complete — to stress-test edge cases).

No customer data in the benchmark. Ever.

### B.4 Labels Per Example

| Label | Domain | Notes |
|---|---|---|
| `is_clear` | bool | Is the requirement understandable to a competent reader? |
| `is_complete` | bool | Are key behavioral details present? |
| `is_testable` | bool | Can a QA engineer write an objective verification? |
| `has_ambiguity` | bool | Is any subjective/vague phrasing present? |
| `expected_test_categories` | set | Which of {positive, negative, boundary, error, security, performance} a competent QA would propose. |

Plus a free-text `expected_clarifying_questions` field — used for qualitative review, not metrics.

### B.5 Labelling Process

1. **Two independent labellers.** At MVP, the founder + one external QA contractor. Labellers do not see each other's labels.
2. **Inter-rater agreement target:** Cohen's kappa ≥ 0.60 per label across the full set. Below that, the label definition itself is the problem and must be tightened.
3. **Disagreement resolution:** a third reviewer (rotating; can be the second labeller from a prior batch) adjudicates disagreements; adjudication notes are preserved.
4. **Time budget:** ~5 minutes per example per labeller. 100 examples × 2 labellers ≈ 16 hours of human labelling.
5. **Refresh cadence:** train set re-labelled quarterly; held-out test re-labelled annually unless a calibration drift is detected.
6. **Provenance:** every label carries labeller ID, timestamp, kappa-batch ID.

### B.6 Metrics and Shipping Targets

Headline metrics, computed monthly on the held-out test set:

| Metric | Target (MVP ship) | Stretch (post-MVP) |
|---|---:|---:|
| Ambiguity flag — precision | ≥ 0.75 | ≥ 0.85 |
| Ambiguity flag — recall | ≥ 0.60 | ≥ 0.75 |
| Testability flag — precision | ≥ 0.70 | ≥ 0.80 |
| Testability flag — recall | ≥ 0.60 | ≥ 0.75 |
| Composite score — Spearman ρ vs human composite | ≥ 0.55 | ≥ 0.70 |
| Suggested test category — exact-set match rate | ≥ 0.50 | ≥ 0.65 |
| Suggested test category — any-overlap rate | ≥ 0.80 | ≥ 0.90 |
| False-positive rate for severe flags | < 0.20 | < 0.10 |
| Confidence calibration — Brier score | ≤ 0.20 | ≤ 0.15 |
| Citation-resolution rate | 1.00 | 1.00 |

Precision/recall thresholds for severe flags (suppress all output) are tighter because severe flags drive the most user friction.

### B.7 CI Integration

- Eval set lives in a private repo (`qip-benchmark`), never bundled in the app image.
- A nightly job runs the full held-out test against current production prompts; results posted to a dashboard.
- Pull requests touching prompts, retrieval, or the confidence formula must run the train set and report deltas in PR comments. Held-out is not run on PRs (prevents tuning to test).
- Red-line gate: any PR that drops a headline metric below the MVP target by more than 5% blocks merge.

### B.8 What the Benchmark Deliberately Does Not Measure
- End-to-end Release Readiness pack quality — too few examples, too project-specific.
- Knowledge Model construction quality — separate model-quality eval in Phase 2.
- Agent acceptance rate — measured live, not synthetically.

### B.9 Risks Specific to the Benchmark

| Risk | Mitigation |
|---|---|
| Benchmark drift — frontier LLMs train on public material and improve "for free" on it | 20% adversarial split keeps the bar moving; refresh annually |
| Founder labels reflect founder bias | Mandatory second labeller; kappa gate enforces convergence |
| Test-set leakage into prompts | Held-out set never visible to prompt-tuning loops |
| Customers ask "how do you know?" and we have no answer | Publish methodology (not data) externally — turns risk into trust collateral |

### B.10 Definition of Done

- 100 examples labelled with kappa ≥ 0.60 on all five labels.
- Nightly run wired to dashboard; PR check wired to CI.
- All MVP targets met on held-out set with current prompts.
- Brier score and per-component calibration plots published internally.
- One-page external "How we measure quality" doc drafted (for sales).
