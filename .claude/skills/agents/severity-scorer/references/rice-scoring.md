# RICE Scoring for B2B Data-Product Theme Prioritization

Reference guide for applying RICE to scored VoC themes in a B2B real-world-data context (de-identified claims/EHR data licensed to life-science clients). Adapted from Intercom's original RICE framework (Sean McBride, 2016), reinterpreted so that Reach, Impact, and Effort mean what they mean for a *data product sold to a small number of high-value clients* — not a consumer app with millions of users.

## Overview

RICE scores initiatives across four dimensions:

- **R**each — How big is the opportunity? (clients / studies / addressable segment — **not** end-user count)
- **I**mpact — How much strategic/revenue value if we serve it?
- **C**onfidence — How much do we trust the signal?
- **E**ffort — How hard is the *data* lift (acquisition, curation, linkage, informatics)?

The score is not an absolute measure of value — it is a structured argument that makes assumptions explicit and challengeable. In B2B we compute it **two ways**: a client-count RICE and a revenue-weighted RICE$.

## Formula

```
RICE  = (Reach * Impact * Confidence) / Effort
RICE$ = (RevenueReach * Impact * Confidence) / Effort
```

The consumer `/8` normalizer is **dropped** — B2B Reach (clients/studies) is already small and human-readable. `RevenueReach` weights the backing accounts by `arr-context` (whale=4, strategic=3, mid=2, small=1, or actual ARR when known). Present both rankings; the gap between them is the revenue-weighting insight.

## Component Scoring Guides

### Reach

**What it measures:** the size of the opportunity the data asset would serve. **Not** the number of end users / patients.

**How to estimate from B2B VoC data:**

1. Start with `segment_distribution` in the registry — `distinct_accounts` and `by_account` tell you how many real buyers have raised the theme.
2. Generalize from observed accounts to the **comparable-buyer segment** using market context (`analyst-note`, `conference-intel`): if 4 oncology-RWE buyers raised it and analysts size that buyer segment at ~30, Reach is grounded in both.
3. Alternatively, count the **studies / use-cases** the asset would unblock if that is the more natural unit (e.g., "every oncology survival study needs this").
4. Do not invent numbers. Cite the basis (observed accounts + named market estimate).

**Scale:** a real count (clients, prospects, or studies) or a defensible segment estimate. Do **not** use a 1–5 scale — real numbers force honest, auditable estimation.

**Caution — don't double-count:** an account counted in the observed set and again in the segment estimate is one buyer. Use the segment estimate as the reach and treat observed accounts as the evidence that the segment is real, not as additive reach.

**Attribution-limited signal:** market chatter with no named account (`conference-intel`, `analyst-note`) informs the *segment* estimate but is not itself a distinct account. Don't let it inflate reach as though each mention were a buyer.

### Impact

**What it measures:** the strategic/revenue value of serving the need — a blend of revenue impact, strategic fit, and right-to-win. Depth, not breadth (breadth is Reach).

| Score | Label | Indicators |
|-------|-------|-----------|
| 1 | Marginal | Nice-to-have. Marginal revenue, no strategic or competitive consequence. "It'd be a minor plus." |
| 2 | Moderate | Meaningful revenue or competitive value; strengthens deals in motion; defensible right-to-win. "This would help us win/expand this account." |
| 3 | Strategic | Unlocks or defends significant revenue, opens a segment, or is a clear differentiator we can win. Loss cedes ground to a competitor. "We lost the deal because we didn't have this." |

**Rules:**
- Score on the strategic stakes, evidenced by quotes (a blocked study, a named lost deal, a competitor comparison).
- Do not conflate Impact with Reach. A theme that is strategic for 5 whale accounts is Impact 3, Reach 5 — not Impact 1 because "it's only 5 clients."
- A win/loss quote ("we chose the competitor because they had X") is the strongest Impact-3 evidence in B2B.

### Confidence

**What it measures:** how much you trust the signal behind the scores. B2B VoC is low-N, so the base is conservative.

**Base rate:** **70%** for a theme with first-hand signal from multiple distinct accounts across more than one channel, spread over time.

**Adjustment rules (additive, applied to the base):**

| Condition | Adjustment | Rationale |
|-----------|------------|-----------|
| Single-account concentration: >50% of mentions from one account (≥3 accounts present) | -20% | The theme may be one buyer's idiosyncrasy, not market demand |
| Recency / single-deal-cycle: >50% from the latest period or one deal | -15% | The urgency may be the deal clock, not a durable shift |
| Low account count: <3 distinct accounts | -20% | A handful of mentions from 1–2 accounts is 1–2 data points |
| Sales-relay / optimism: mostly `sales-relay` / `source-firsthand:false` | -20% | Relayed "they'd buy if…" systematically overstates demand |
| Persona imbalance: economic buyer absent (champion-only) — **only at ≥3 distinct accounts** | -10% | Technical enthusiasm is not purchase intent. Suppressed below 3 accounts: unmeasurable at 1–2 accounts and the −20% low-account penalty already covers the thin signal. Mirrors the bias-auditor's Check 4, gated by Check 3. |

**Floor:** 20%. Below 20%, flag "too uncertain to score" — report Kano but skip RICE ranking.

**Integration with the bias-auditor:** each auditor flag maps to one of these reductions. Do not double-penalize the same underlying problem; reconcile the auditor flag with the matching adjustment.

### Cross-Account Corroboration (the positive signal)

In B2B, the antidote to single-account and relay bias is **the same ask arriving first-hand from structurally independent accounts.** That convergence is the strongest confidence booster.

- First-hand from 3+ distinct accounts: **+10%**
- …and that corroboration also reaches the unstructured/market tier (`analyst-note` / `conference-intel`) **or** spans all three channel tiers: **+15%** — applied *instead of* the +10%, not additive. Corroboration confined to the structured + semi-structured tiers (e.g., a client-call + an RFP from the same buyers) stays at +10%: pipeline signal is correlated, so the top boost is reserved for corroboration from outside your pipeline.
- Win/loss signal present (a lost/churned account corroborates): **+5%** (stacks on the account boost)
- Cap: 95%. Boosts apply AFTER negative adjustments.

Channel tiers:
- **Structured:** client-call, discovery, sales-call, win-loss
- **Semi-structured:** rfp, survey, ticket
- **Unstructured:** conference-intel, sales-relay, analyst-note

### Effort (data feasibility, not engineering sprints)

**What it measures:** the work to build the *data capability* — acquisition, curation, linkage, and clinical-informatics validation.

| Score | Label | Description |
|-------|-------|-------------|
| 1 | Trivial | Already licensed / in-corpus; minor curation or documentation. |
| 2 | Small | Existing data; moderate curation or a straightforward derived variable. |
| 3 | Medium | New data partner OR non-trivial linkage to existing assets; standard informatics validation. |
| 4 | Large | New data acquisition + complex patient-level linkage across sources; significant informatics validation. |
| 5 | Major | Net-new source with regulatory/compliance lift, novel linkage, and heavy validation. |

**Rules:**
- When in doubt, round up. Effort is the denominator — underestimating inflates RICE.
- Consider the full data lifecycle: sourcing/licensing, de-identification, linkage, QC, documentation, ongoing refresh.
- *(Future: a `data-feasibility` skill will feed this estimate.)*

## Worked Example: THM-001

**Theme:** "Mortality / death-index linkage gap blocks oncology survival analysis"
**Total mentions:** 9 · **Distinct accounts:** 4 · **win_loss_present:** true
**Segment distribution:** accounts — Northwind Bio (whale, 3), Cprime Therapeutics (strategic, 2), Halden Labs (strategic, 2), Estuary Bio (mid, 1, lost deal), + 1 attribution-limited conference mention. Personas: rwe-scientist (4), data-buyer (3), medical-affairs (1), unknown (1). Channels: client-call (3), discovery (2), rfp (1), win-loss (2), conference-intel (1). Source: first-hand 8, relay 0.

### Kano Classification (Pass 1)
**basic** — Clients treat survival/overall-survival endpoints as table stakes for oncology RWE. Language is blocker-framed ("we can't run the OS analysis without a reliable death date") and references competitor benchmarks ("the other vendor links the death index"). Absence kills the use case.

### RICE Scoring (Pass 2)

**Reach: 30 (clients/studies)**
- Observed: 4 distinct accounts raising it first-hand across the oncology-RWE segment.
- Generalization: an `analyst-note` input sizes the oncology-RWE buyer segment that needs survival endpoints at ~30 comparable buyers. The 4 observed accounts plus a lost deal indicate the segment is real.
- Basis cited; attribution-limited conference mention supports the segment estimate but is not counted as a 5th account.

**Impact: 3 (strategic)**
- Blocks a core HEOR/RWE use case (survival analysis), named explicitly in a **lost deal** (Estuary Bio chose a competitor with death-index linkage) → direct right-to-win evidence.
- Strategic to the oncology-data push; defends and opens revenue in the segment.

**Confidence: 90%**
- Base: 70%
- No single-account concentration (top account = 3/9 = 33%, <50%), no recency skew (spread over the quarter), 4 distinct accounts (≥3), zero relay, economic buyer present (data-buyer ×3) → no negative adjustments.
- Corroboration: first-hand across 3 channel tiers (structured client-call/discovery/win-loss + semi rfp + unstructured conference) → **+15%**; win/loss present → **+5%** → 70 + 20 = **90%**.

**Effort: 4 (large)**
- Requires acquiring a death-index/mortality source, patient-level linkage to the claims/EHR spine, and clinical-informatics validation of date accuracy. Multi-quarter data lift, no architectural blocker but real acquisition + linkage work.

**RICE:**
```
(30 * 3 * 0.90) / 4 = 81 / 4 = 20.3
```

**RICE$ (revenue-weighted):**
```
RevenueReach = whale(4) + strategic(3) + strategic(3) + mid(2) = 12
(12 * 3 * 0.90) / 4 = 32.4 / 4 = 8.1
```

**The revenue-weighting insight:** suppose a faster-delivery theme has Reach 50 (raised by many mid/small accounts) and the same Impact/Confidence/Effort → higher plain RICE. But its RevenueReach is dominated by small accounts, so its RICE$ is *lower* than THM-001's. By client count, faster delivery wins; by dollars at stake, the mortality linkage wins. **Show the council both** — that disagreement is the decision.

## Common Pitfalls

### Pitfall 1: Confusing observed accounts with segment reach
Four accounts raised it; the segment is ~30. Reach is the segment estimate (with the 4 as evidence), not 4 + 30. Don't add observed accounts to the segment they belong to.
**Fix:** estimate the comparable-buyer segment, cite the observed accounts as proof it's real.

### Pitfall 2: Mistaking mention volume / one loud whale for demand
A whale account that mentions a theme ten times is one data point with a big voice. Ten mentions ≠ ten buyers.
**Fix:** score Reach on distinct accounts + segment, not mention count; let single-account concentration and the RICE$ split surface the distortion.

### Pitfall 3: Trusting relayed optimism
"Sales says three prospects would sign if we had X." Relayed asks are optimism-prone.
**Fix:** apply the −20% sales-relay penalty; require first-hand confirmation before the theme outranks first-hand demand.

### Pitfall 4: Sandbagging the data-effort estimate
Effort is the denominator and, for data products, hides in licensing, linkage, and informatics validation — not code.
**Fix:** estimate the full data lifecycle; when uncertain, round up.

### Pitfall 5: Treating RICE as a verdict / ignoring Confidence
A RICE of 20 at 90% confidence is a different signal than 20 at 30%. And RICE vs RICE$ disagreements are information, not noise.
**Fix:** always present scores with rationale, both rankings, and a flag when Confidence < 50%. When two themes are within ~20%, let judgment break the tie.
