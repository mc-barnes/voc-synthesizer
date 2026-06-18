# UAT Results — VoC Synthesizer B2B Re-Dome

**Branch:** `redome-b2b` · **UAT date:** 2026-06-18 · **Scope:** the re-dome from patient-experience VoC → B2B life-science RWD VoC (per [RE-DOME.md](RE-DOME.md)).

**Method**
- **UAT #1 — skeptical product-council read.** Traced every number in `digest-2026-W22` + `bias-audit-2026-W22` back to the registry, theme docs, the two scoring SKILLs, and all 18 inputs.
- **UAT #2 — clean-room reproduction.** Three firewalled subagents independently re-ran extract / score / audit from the raw inputs (blind to the committed outputs); diffed against committed.
- **UAT #3 — new-call end-to-end.** A synthesized first-hand call run through transcript-cleaner → extract → score → audit; verified the incremental rollup/flag transitions.

---

## Verdict

**Acceptance-worthy with fixes.** The pipeline reproduces in substance (same themes, groupings, counts, six bias flags, structurally identical RICE$ ranking); the committed example is accurate (where the fresh run differed on counts, the committed values were the correct ones); and the 7-check bias engine behaves correctly, including correct flag *transitions* on new input. Open items are **rubric-precision and data-hygiene, not logic defects.** Two P0s gate "present to a product council."

---

## Acceptance scorecard (RE-DOME §7)

| # | Criterion | Status | Evidence |
|---|---|---|---|
| 1 | CLAUDE.md domain config B2B; no patient-experience prose | ✅ PASS | Config = `rwd-life-science-data-products`; prose fully B2B. |
| 2 | grep `.claude/` clean of consumer terms | ✅ PASS | tiktok/instagram/caregiver = 0; "patient" only in RWD patient-level-data senses (patient-level linkage, patient-record) — load-bearing, correct. |
| 3 | bias-auditor emits the checks; panel raises seeded biases | ✅ PASS | Auditor ships **7** checks (RE-DOME's "8" was stale; now corrected). Fresh panel raised single-account (THM-004), relay (THM-005), win/loss, revenue-weighting (via RICE$). |
| 4 | severity-scorer RICE reflects data-product Reach/Effort | ✅ PASS | Reach = clients/studies/segment; Effort = data acquisition/linkage feasibility. Caveat: Reach is unanchored → **P1-4**. |
| 5 | example digest credible to a product council | ⚠️ PARTIAL | Credible & self-consistent, but gated on **P0-1** (cross-tier rule) + **P0-2** (line anchors) for final council use. |
| 6 | no real client names / PII | ✅ PASS | 8 fictional accounts; people referenced by role only; cleaner redacts PII on new input (UAT #3). |

---

## Prioritized punch list

### P0 — gates "present to council"
- [ ] **P0-1 · Reconcile the cross-tier confidence rule.** *(severity-scorer SKILL corroboration boost; re-score THM-003/THM-006; digest)* — SKILL says "+15% across **2+** channel tiers," but the committed example gives 2-tier themes only **+10%** (reserving +15% for spanning to the unstructured/market tier). A fresh scorer reading it literally gives THM-006 **85% → RICE 21 / RICE$ 8.5**, overtaking THM-001 for **#1**. Decide intent, fix the wording, re-score. *(UAT#1 F1; confirmed UAT#2)*
  - **Decision (2026-06-18):** adopt the **conservative** reading — `+10%` for first-hand across 3+ distinct accounts; **`+15%` only when the corroboration also reaches the unstructured/market tier (analyst-note / conference-intel) or spans all three tiers.** Rationale: reserve the top confidence boost for signal corroborated beyond your own deal pipeline (an RFP + a call from the same buyers are correlated); keeps THM-001 (market-corroborated, lost-deal-backed) at #1. **Committed scores already match this rule → SKILL-wording fix only, no re-score.**
- [ ] **P0-2 · Fix the 15 broken quote line-anchors.** *(examples/themes/_registry.yaml; harden theme-extractor)* — Every `linked_quotes.line` points ~3–5 lines high (into frontmatter/heading). Root cause (UAT#3): line numbers computed against differently-whitespaced text than the saved file. Fix = regenerate against the saved files (table below) **and** harden the extractor to count against the saved file or switch to a quote-text anchor. *(UAT#1 F2; confirmed UAT#2; root-caused UAT#3)*

### P1 — correctness / robustness (before relying on scores)
- [ ] **P1-3 · Unify low-N persona handling across the two SKILLs.** — Scorer applies −10% "economic-buyer-absent" even at <3 accounts; auditor calls persona "noise <3 accounts" and doesn't flag. They disagree below 3 accounts (THM-002), agree at ≥3 (THM-005, UAT#3). Recommend **suppress the scorer's −10% below 3 distinct accounts** (matches the committed 50% for THM-002); state it in both SKILLs. *(UAT#2 F4; narrowed UAT#3)*
  - **Decision (2026-06-18):** **suppress the scorer's −10% economic-buyer-absent penalty below 3 distinct accounts** (mirror the auditor's low-N discipline; both fire at ≥3 accounts, as on THM-005 in UAT#3). Rationale: persona balance is unmeasurable at 1–2 accounts and the theme already takes the −20% low-account penalty — stacking persona double-counts low-N. **Committed THM-002 stays 50% → SKILL-wording fix only, no re-score.**
- [ ] **P1-4 · Anchor Reach.** — Base RICE isn't reproducible (Reach is an unanchored estimate: THM-004 8 vs 30; THM-005 swings ~5×; fresh base-RICE ranking reordered). RICE$ stays structurally robust. Fix: record each theme's Reach derivation + market-intel source in the registry; have the extractor emit a reach anchor (observed accounts + any analyst/conference segment figure); make **RICE$ the primary council ranking** and label base RICE directional. *(UAT#2 F5; confirmed UAT#3)*
- [ ] **P1-5 · State the RICE$ formula in the digest.** — Council-facing digest shows "RICE$ 8.1" with no definition. Add a footnote: `RICE$ = (RevenueReach × Impact × Confidence) / Effort; RevenueReach = Σ per-account ARR weight (whale 4 / strategic 3 / mid 2 / small 1)`, and note RICE & RICE$ are separate rankings on different scales. *(UAT#1 F4)*

### P2 — clarity / precision / hygiene
- [ ] **P2-6 · Codify corroboration-damping on concentrated themes.** *(severity-scorer SKILL)* — The example correctly withheld the cross-tier boost on THM-004 (single-account-concentrated); the SKILL doesn't say to. State that corroboration boosts require independent accounts and are damped when one account >50%. *(UAT#2 F6)*
- [ ] **P2-7 · Incremental audits need full-registry context.** *(bias-auditor SKILL)* — The "flag win/loss only on the highest-ranked themes" rule over-flagged THM-007 when the auditor saw only 2 themes (UAT#3). Note that the rule requires the full theme set. *(UAT#3)*
- [ ] **P2-8 · Fix the "Top Themes 1–4" sort.** *(voc-weekly-digest SKILL; digest)* — It mixes RICE and RICE$ silently (THM-004 RICE 3 sits above THM-007 RICE 8). State the sort key, or show one ranked table with both columns. *(UAT#1 F5)*
- [x] **P2-9 · Fix stale "8 checks" → "7".** — Done in this pass (RE-DOME §4 build note + §7.3). *(UAT#1 F6)*
- [ ] **P2-10 · Make two auditor conventions deterministic.** *(bias-auditor SKILL)* — (a) win/loss standalone exemplar = highest-RICE theme per the SKILL wording (committed chose THM-006; fresh UAT#2 chose THM-004); (b) recency folded-into-concentration vs raised separately. *(UAT#2 F7)*
- [ ] **P2-11 · Digest/audit polish.** — (a) audit ARR-context % sums to 89% — add a "market / —" row for the 2 attribution-limited inputs; (b) registry `by_arr_context` is mention-weighted while RICE$ RevenueReach is account-weighted — add a one-line note so `whale: 4` isn't misread as 4 whale accounts; (c) Kano edges: THM-004 "basic" vs the scorer's own delighter heuristic #4 ("nobody links specialty-pharmacy data this way"); THM-007 "basic" vs its own "not a hard current blocker" rationale. *(UAT#1 F7)*
- [ ] **P2-12 · (Optional, fixture) Seed a ≥3-account, buyer-absent theme** so the example set demonstrates Check 4 (role/persona imbalance) firing — it never fires on the current W22 set because every ≥3-account theme has an economic buyer. *(UAT#1 F3)*

---

## P0-2 — line-anchor correction table (registry-claimed → true)

| Input file (`examples/inputs/`) | Quote | Claimed | True |
|---|---|---|---|
| client-call-2026-05-12-001.md | "the blocker is mortality…" | 11 | **16** |
| discovery-2026-05-13-001.md | "Without a validated death/mortality linkage…" | 11 | **16** |
| win-loss-2026-05-18-001.md | "it came down to mortality data…" | 15 | **18** |
| client-call-2026-05-14-001.md | "…pushing deeper into oncology EHR…" | 13 | **17** |
| client-call-2026-05-14-001.md | "…needs documented provenance…" | 11 | **15** |
| client-call-2026-05-20-002.md | "That EHR-depth expansion…" | 12 | **16** |
| survey-2026-05-26-001.md | "Get the monthly data to us faster…" | 13 | **17** |
| ticket-2026-05-27-001.md | "…a six-week lag again…" | 14 | **18** |
| client-call-2026-05-21-001.md | "…single biggest hole" | 11 | **15** |
| discovery-2026-05-22-001.md | "…same therapy-capture gap everyone has" | 11 | **15** |
| sales-relay-2026-05-19-001.md | "they'd sign this quarter…" | 11 | **15** |
| sales-relay-2026-05-26-002.md | "…more complete lab values with longer history" | 11 | **15** |
| rfp-2026-05-15-001.md | "Provenance: provide source lineage…" | 16 | **20** |
| discovery-2026-05-23-001.md | "tying claims and EHR to the same patient record…" | 11 | **15** |
| client-call-2026-05-27-002.md | "…claims-to-EHR patient-record linkage" | 11 | **15** |

---

## Verified sound — do not re-litigate

- **RICE base math exact** on all 6 scored themes; **RICE$ fully reproducible** (RevenueReach formula).
- **Every count traces to the 18 inputs** — mentions, distinct accounts, week split (5/9/4), channel-tier split (11/3/4), persona/ARR/source rollups. The committed registry is accurate; where fresh agents differed on counts, the *fresh agents* slipped (e.g. misfiling May-15 into W21), not the committed values.
- **All 6 raised bias flags individually correct**; **low-N discipline applied correctly** (recency folded into concentration on THM-004; no flag-stacking on 2-account themes); **WoW% correctly suppressed** below the count floor.
- **Check 4 correctly silent** on the W22 set (no ≥3-account theme lacks an economic buyer) — confirmed independently in UAT#2.
- **No synthetic quotes** (all verbatim-traceable); **no real client names / PII.**
- **New-call pipeline (UAT#3) correct end-to-end:** cleaner redacts PII + assigns a synthetic alias; extractor matches existing themes (no spurious new theme) and correctly rejects a stated non-need (the "delivery not a concern" line); threshold-crossing + flag transitions (low-account **clears**, relay **softens** 100%→67%, Check 4 **activates**, RICE$ rises on a strategic account) all correct; Kano change correctly **proposed, not applied**.

---

## Notes

- **Nothing in the pipeline or examples was modified during UAT** (read-only / in-memory reproduction). This doc + the RE-DOME §4/§7 annotations are the only changes from the UAT.
- The UAT#3 cleaned input (`discovery-2026-06-16-001.md`) was held in-memory, not written to `examples/inputs/`. Persisting it + regenerating the registry/digest/audit is part of **P0-2** if you want the example set to include it.
- Suggested fix order: **P0-1 → P0-2 → P1-3 → P1-4 → P1-5**, then P2 cleanup. P0-1 and P1-3/P1-4 are SKILL-wording decisions (your call on intent); P0-2 and the rest are mechanical once those are set.
