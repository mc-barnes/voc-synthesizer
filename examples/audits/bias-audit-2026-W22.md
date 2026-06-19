---
type: bias-audit
period: 2026-W22
generated: 2026-05-27
themes-audited: 7
---

## Bias Audit Report

**Run date:** 2026-05-27
**Themes audited:** 7 (active only)
**Inputs analyzed:** 18
**Distinct accounts in sample:** 8 (+ 2 attribution-limited market sources)
**Verdict:** BIAS FLAGS RAISED — review before roadmap commitment

---

### Findings

- **BA-001 [ACCOUNT CONCENTRATION]** THM-004: "Specialty-pharmacy dispensing linkage"
  **Finding:** 67% of THM-004 mentions from Northwind Bio (4/6). Next highest: Halden Labs / Vantor Pharma (1 each). Distinct accounts: 3.
  **Risk:** One whale account's priority read as market-wide demand. The repeated W21 Northwind calls also drive the theme's recency lean — same source, two symptoms; recency is intentionally folded in here rather than raised as a separate flag (low-N discipline — don't double-count one account's cluster).
  **Recommendation:** Require corroboration from 2+ independent accounts before this anchors the roadmap. If absent outside Northwind, treat as an account-specific (bespoke) request, not a portfolio bet.

- **BA-002 [SALES-RELAY]** THM-005: "Lab-value completeness & history"
  **Finding:** 100% of THM-005 mentions are second-hand (`sales-relay` / `source-firsthand:false`). First-hand client mentions: 0.
  **Risk:** "They'd sign if we had X," relayed by reps who want the deal — optimism-prone and unvalidated with the clients' science teams.
  **Recommendation:** Discount against first-hand signal. Convert to a direct discovery/client call before treating as validated demand. (Also <3 mentions — not scored.)

- **BA-003 [CONFIRMATION]** THM-002: "Oncology EHR depth expansion"
  **Finding:** Aligns with the `ehr-data-expansion` and `oncology-data-depth` strategic bets. 1 of 3 mentions is market-level analyst commentary framing the bet, not independent buyer demand. Evidence independence: moderate.
  **Risk:** Signal that conveniently confirms a decision already made looks better-evidenced than it is.
  **Recommendation:** Have someone not invested in the EHR push review the evidence base. Require independent first-hand corroboration before it anchors the roadmap.

- **BA-004 [LOW ACCOUNT COUNT]** THM-002 (2 accounts) · THM-005 (2 accounts)
  **Finding:** Both themes rest on <3 distinct accounts. Concentration/recency not stacked here (low-N discipline).
  **Risk:** Distribution analysis unreliable; candidate signals, not validated themes.
  **Recommendation:** Treat as candidates; do not draw conclusions until ≥3 independent accounts are represented.

- **BA-005 [WIN/LOSS ASYMMETRY]** THM-006: "Data provenance & documentation"
  **Finding:** A high-ranked basic gate (RICE 20) with all signal from active accounts and zero win-loss/churn input.
  **Risk:** Weak provenance is exactly the kind of thing that loses deals quietly — and we have no lost-deal view of it.
  **Recommendation:** Source win/loss and churn interviews for provenance before treating its prioritization as settled.

- **BA-006 [RECENCY/DEAL-CYCLE]** THM-003: "Faster monthly data delivery"
  **Finding:** 3 of 4 mentions in 2026-W22 (75%), 3 distinct accounts.
  **Risk:** A late-month cluster may be a cycle artifact rather than a durable shift.
  **Recommendation:** Watch across the next cycle before committing; the signal is broad by account but recent.

### Systemic Patterns

- **Win/loss coverage gap (systemic).** Only THM-001 carries any win-loss/churn signal. Six of seven themes rest entirely on active accounts — a sample-wide survivorship risk. Stand up a win/loss interview stream; it is the single highest-leverage gap in this sample.
- **Revenue concentration.** The whale/strategic signal sits in THM-001 / THM-004 / THM-006; the broadest-by-mention theme (THM-003) is entirely mid/small accounts. The revenue-weighted ranking (RICE$, in the severity report) is where this is reconciled — do not rank on mention count alone.

### What Looks Sound

- **THM-001: "Mortality / death-index linkage gap"** — Backed by 4 distinct accounts across 3 channel tiers (client-call/discovery/win-loss + rfp + conference), all first-hand, with lost-deal corroboration. No flags. The model of a defensible theme.
- **THM-007: "Claims-to-EHR patient-record linkage"** — 3 distinct accounts, first-hand, economic buyer present, even spread across 3 weeks. Clean; only limitation is single channel tier (both structured).

### Sample Composition

| Dimension | Segment | Count | % of Total |
|-----------|---------|-------|-----------|
| Account | Northwind Bio | 4 | 22% |
| Account | Cprime Therapeutics | 3 | 17% |
| Account | Halden Labs | 2 | 11% |
| Account | Vantor Pharma | 2 | 11% |
| Account | Meridian Oncology | 2 | 11% |
| Account | Estuary / Sable / Kestrel | 1 each | 17% |
| ARR-context | whale | 4 | 22% |
| ARR-context | strategic | 5 | 28% |
| ARR-context | mid | 3 | 17% |
| ARR-context | small | 4 | 22% |
| ARR-context | market / — (attribution-limited; no account) | 2 | 11% |
| Persona (client role) | rwe-scientist | 5 | 28% |
| Persona (client role) | data-buyer | 4 | 22% |
| Persona (client role) | heor / med-affairs / champion | 5 | 28% |
| Persona | unknown (relay/market) | 4 | 22% |
| Channel | client-call | 6 | 33% |
| Channel | discovery | 4 | 22% |
| Channel | rfp/survey/ticket | 3 | 17% |
| Channel | win-loss | 1 | 6% |
| Channel | sales-relay | 2 | 11% |
| Channel | conference-intel/analyst-note | 2 | 11% |
| Source | first-hand | 16 | 89% |
| Source | sales-relay (second-hand) | 2 | 11% |
| Attribution | named-account | 16 | 89% |
| Attribution | attribution-limited | 2 | 11% |
| Week | 2026-W20 | 5 | 28% |
| Week | 2026-W21 | 9 | 50% |
| Week | 2026-W22 | 4 | 22% |

> ARR-context counts above are **mention-weighted** (mentions per tier), not account counts — e.g., THM-004's `whale: 4` in the registry is 4 mentions from **one** whale account (Northwind), not 4 whale accounts. The severity-scorer's RICE$ RevenueReach is **account-weighted** (one arr-weight per backing account), so the two can coincide in value while meaning different things. The "market / —" row is the 2 attribution-limited sources (conference-intel, analyst-note) with no named account; with it the column sums to 100%. Revenue-weighted ranking is the scorer's job (RICE$).

---

*Generated by bias-auditor agent. All flags are advisory — they inform confidence levels, not veto decisions. See references/response-bias.md for methodology.*
