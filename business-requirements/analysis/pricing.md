# Pricing Model — Quality Intelligence Platform

This document converts the hybrid pricing decision (subscription + usage allowance, three tiers) from `decisions.md` §5 into actual numbers. Calibrated against (a) target ICP (50–500 engineers), (b) expected unit cost from FR-034 metering events, (c) competitive anchors.

---

## 1. Cost-Per-Action Model (the Foundation)

Estimated direct LLM/infra cost per metered event, based on Claude Sonnet 4.6 pricing and typical token sizes for this workload (with prompt caching enabled):

| Event | Avg cost (USD) | Notes |
|---|---:|---|
| `document_parsed` | $0.02 | Extraction + embedding for ~15-page document |
| `score_generated` | $0.03 | Per requirement chunk; prompt-cached system prompt |
| `scenario_generated` | $0.06 | Per requirement; ~4 scenarios returned |
| `risk_generated` | $0.05 | Per Collection scan |
| `model_build_run` | $0.80 | Full graph extraction over ~25 documents |
| `agent_invocation` | $0.04 | Average MCP read+suggest |
| `observation_submitted` | $0.01 | Mostly storage, light validation |

Blended cost per "active SDET seat per month": ~$28 (assumes 2 collections built, 6 documents/day scored, 15 scenarios generated/day, 100 agent calls/day, 20 working days).

Gross margin target: 70% on Team tier, 80%+ on Enterprise.

---

## 2. Tier Definitions and Pricing

### Starter — $99 / workspace / month
Target: small QA teams, evaluation pilots, indie engineering teams.

| Dimension | Allowance |
|---|---|
| Workspaces | 1 |
| Seats | Up to 3 |
| Collections | 3 |
| Documents | 200 |
| AI usage allowance | $30 of metered events (~1,000 score+scenario actions) |
| Agent invocations | 1,000 / month |
| Knowledge Model builds | 10 / month |
| Auth | Password + Google SSO |
| Support | Community + email, 48h |
| Audit log retention | 30 days |
| Data residency | US default; no choice |

**Overage policy:** soft warn at 80%, hard pause at 100% — user must upgrade or buy a one-shot allowance top-up ($25 = $30 of metered events).

### Team — $499 / workspace / month base + $35 / seat / month
Target: the ICP — mid-sized engineering orgs (50–500 engineers) with active QA function.

| Dimension | Allowance |
|---|---|
| Workspaces | 1 (additional workspaces at $250/mo each) |
| Seats | Min 5, included in base |
| Collections | Unlimited |
| Documents | 10,000 included; $0.01/doc over |
| AI usage allowance | $400 of metered events; ~$0.10/action overage |
| Agent invocations | 50,000 / month; $0.05 each over |
| Knowledge Model builds | 100 / month |
| Auth | OIDC SSO (Okta, Google, Microsoft, Auth0) |
| Support | Email + Slack-connect, 1 business-day SLA |
| Audit log retention | 1 year, exportable |
| Data residency | US or EU |
| Workspace isolation | Hard |

**Overage policy:** soft cap with email notification at 80%; auto-bill overage in arrears (no service interruption). Customer can set a monthly hard ceiling.

**Recommended landing price at first 10 customers:** discount Team base to $299/mo and seats to $25/mo for design-partner customers in exchange for case study + benchmark contributions. Sunset after 10.

### Enterprise — Custom, $30K+ / year floor
Target: 500+ engineer orgs, regulated industries, multi-business-unit deployments.

| Dimension | Allowance |
|---|---|
| Workspaces | Unlimited |
| Seats | Volume-based |
| Documents, AI usage, agent invocations | Custom; usually 10× Team allowances |
| Auth | OIDC SSO + SCIM provisioning + custom IdP |
| Support | Named CSM, 4-hour SLA, optional 24x7 |
| Audit log retention | 7 years, SIEM export (Splunk, Datadog) |
| Data residency | US, EU, optional in-region |
| Tenancy | Optional single-tenant deployment |
| Security | Pen test reports, security review, MSA |
| Custom contract terms | DPA, BAA on request, custom indemnity |

**Add-ons:**

- SOC 2 Type II evidence (when achieved): $10K / year add-on
- Single-tenant dedicated deployment: $50K / year add-on
- White-glove onboarding + benchmark customization: $15K one-time

---

## 3. Free Tier / Trial

No permanent free tier at MVP. Permanent free tier mostly attracts indie hobbyists who never convert and burn LLM cost.

14-day Team-tier trial with allowances capped at Starter level. No credit card for the first 7 days; credit card required to extend to day 14.

---

## 4. Usage-Allowance Overage Handling

Three policy options, ranked:

| Option | Description | Recommendation |
|---|---|---|
| Auto-bill overage | Soft warnings, no interruption, bill monthly. | Recommended for Team and Enterprise. Lowest user friction. |
| Hard cap | Stop service at 100%. | Use only for Starter and trials. Predictable cost but bad experience for paying customers. |
| Per-tier hard ceiling user sets | Customer chooses their own ceiling above allowance. | Offer as an opt-in setting on Team — for budget-anxious buyers. |

**Critical rule:** users must always be able to read the model and view existing artifacts even when over allowance. Generation pauses; reading does not. Locking customers out of their own data is a renewal-killer.

---

## 5. Pricing Dial Sensitivity

If unit costs come in higher than the estimates in §1, dials move as follows:

- Team AI allowance can drop from $400 → $250 without changing the headline price.
- Team base can rise from $499 → $599 if SSO + audit value testing supports it.
- Per-seat from $35 → $45 is tolerable in this segment.
- Cutting agent invocation allowance is the most dangerous lever — agent usage is the wedge; cheap agent calls drive lock-in. Keep agent invocations generously priced even at the expense of other allowances.

---

## 6. Annual Prepay Discount

- 15% off Team and Enterprise on annual prepay.
- 25% off for design-partner cohort.
- No annual discount on Starter.

---

## 7. What We Are Not Doing at MVP

- Pay-as-you-go / consumption-only pricing — too cognitively heavy for buyers, encourages timid usage.
- Per-agent-call pricing as the headline — buried below allowances; chargeable only on overage.
- Marketplace / agent revenue share — Phase 3.
- Seat-only pricing without allowance — caps platform growth.

---

## 8. Risks Specific to Pricing

| Risk | Mitigation |
|---|---|
| LLM costs collapse faster than expected → allowances feel stingy | Re-tune allowances quarterly; communicate as "upgrade" not "discount" |
| Big customer hits allowance ceiling, surprised by overage | Soft warn at 80%; require admin to acknowledge auto-bill once before charges occur |
| Starter cannibalizes Team | 3-seat cap + 200-doc cap are deliberately tight to push real teams up |
| Enterprise floor too low → underprices a strategic deal | $30K is a floor, not a target; CSM-led pricing on every Enterprise deal |
| Sales motion conflict — self-serve vs sales-led | Self-serve up to Team; Enterprise is sales-led from first touch |

---

## 9. Definition of Done — Pricing

- Tiers, allowances, and prices published on a public pricing page.
- Metering events from FR-034 wired to billing system before any paid customer.
- Overage policy implemented per tier with UI tested for both soft warn and hard-cap flows.
- Trial flow with credit-card capture at day-7 implemented.
- Design-partner contract template drafted.
