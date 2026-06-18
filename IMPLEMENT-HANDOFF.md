# Implementation Handoff — VoC Synthesizer B2B Re-Dome Fixes

**Status:** spec for a fresh session — execute, don't re-derive.
**Date:** 2026-06-18 · **Repo:** `/Users/Sterdb/voc-synthesizer` · **Branch:** `redome-b2b` (UAT consolidation committed at `6ed7cc3`).
**Effort:** Medium (≈5 files; SKILL-wording + one data regen; **no new logic, no re-scoring**).

---

## 0. Context (for a cold session)

The B2B re-dome of this VoC synthesizer passed a 3-step UAT — verdict **acceptance-worthy with fixes**. The findings are consolidated in **[UAT-RESULTS.md](UAT-RESULTS.md)** — read it first; it is the authoritative punch list (file targets, the P0-2 line-anchor correction table, and a "verified sound — do not re-litigate" list). This doc is the build order.

Domain config + conventions: `CLAUDE.md`. Original re-dome spec: `RE-DOME.md` (§7 carries the UAT scorecard).

---

## 1. Locked decisions — DO NOT RE-DERIVE

1. **Cross-tier confidence (P0-1):** corroboration boost = **+10%** for first-hand across 3+ distinct accounts; **+15% ONLY when the corroboration also reaches the unstructured/market tier (`analyst-note` / `conference-intel`) OR spans all three tiers.** (NOT +15 for any 2 tiers.)
2. **Low-N persona (P1-3):** the severity-scorer's **−10% "economic-buyer-absent" penalty applies only at ≥3 distinct accounts** (suppressed below; mirrors the bias-auditor's low-N discipline).
3. **NO re-scoring.** Both decisions match what the committed example already computed (THM-001 stays #1; THM-002 stays 50%). Do **not** change any `rice_score` / `rice_components` / RICE$ in the registry or theme docs. These are wording fixes that make the prose match the existing scores.
4. Locked & untouched: architecture, panel order, registry schema, ID schemes, the 7-check taxonomy, RICE/RICE$ formulas, 5 personas + `unknown`, low-N discipline. **Surgical changes only.**

---

## 2. Build order

### Batch A — P0 (gates council use)
- **A1 · `examples/themes/_registry.yaml`** — correct the 15 `linked_quotes.line` values per the **P0-2 line-anchor correction table in UAT-RESULTS.md**. Verify each by re-reading the target input file.
- **A2 · `.claude/skills/agents/theme-extractor/SKILL.md`** — harden line citation so this can't recur: `line` must be computed against the **saved** file (re-read to confirm), or switch to a quote-text anchor. (Quote Selection section / Rule 7.)
- **A3 · `.claude/skills/agents/severity-scorer/SKILL.md`** — reword "Cross-Account Corroboration (the positive signal)" to state the locked P0-1 rule explicitly (+10 for 3+ accounts; +15 only when reaching the market/unstructured tier or all 3 tiers). Keep the THM-001 worked example consistent.

### Batch B — P1 (correctness + council transparency)
- **B1 · `.claude/skills/agents/severity-scorer/SKILL.md`** — in the Confidence adjustments, add: persona-imbalance −10% applies only at ≥3 distinct accounts (suppressed below, per low-N discipline). Cross-reference the bias-auditor's Check 3/4.
- **B2 · `.claude/skills/voc-weekly-digest/SKILL.md` + `examples/digests/digest-2026-W22.md`** — add a RICE$ formula footnote (`RICE$ = (RevenueReach × Impact × Confidence) / Effort; RevenueReach = Σ per-account ARR weight: whale 4 / strategic 3 / mid 2 / small 1`); present **RICE$ as the primary ranking**, base RICE labeled directional; note RICE & RICE$ are different scales. (P1-4 minimal + P1-5.)

### Batch C — P2 (clarity/hygiene) — details in UAT-RESULTS.md P2-6…P2-12
P2-6 corroboration-damping on concentrated themes (severity-scorer) · P2-7 incremental-audit needs full registry context (bias-auditor) · P2-8 digest "Top Themes" sort key · P2-10 deterministic win/loss-exemplar + recency-fold conventions (bias-auditor) · P2-11 audit ARR% "market" row + "`by_arr_context` is mention-weighted" note + Kano edges (THM-004, THM-007) · P2-12 *(optional)* seed a ≥3-account buyer-absent theme to demonstrate Check 4. (P2-9 already done.)

---

## 3. Verify
After Batch A+B, **re-run the panel on `examples/inputs/`** — a clean/firewalled subagent is ideal (blind to committed outputs). Confirm the example still reconciles: same 7 themes, same counts, **THM-001 #1**, **THM-002 50%**, the 6 bias flags, and the now-correct line anchors. The digest should read with RICE$ primary + the formula footnote. **Nothing in the scores should move** — if a score changes, a wording edit went too far; revert and re-check against §1.

---

## 4. Boundaries
Synthetic only (no real client names / PII). Don't change the registry schema, IDs, panel order, or any score. Surgical edits — don't refactor unrelated prose. This plan is **approved** (confirm-before-implementing already satisfied); per the owner's workflow, run `/review-code` after the build if it crosses the threshold, then hand back for UAT.

---

## Execute prompt (paste into a fresh session)

```
Open /Users/Sterdb/voc-synthesizer (branch redome-b2b) and read IMPLEMENT-HANDOFF.md,
then UAT-RESULTS.md. Execute the fix punch list in the build order in §2 (Batch A → B → C),
honoring the locked decisions in §1 — especially: do NOT re-score anything (the two
decisions already match the committed scores). After Batch A+B, re-run the voc panel on
examples/inputs/ to confirm the example still reconciles (THM-001 #1, THM-002 50%, 6 flags,
corrected line anchors). Synthetic data only; surgical edits.
```
