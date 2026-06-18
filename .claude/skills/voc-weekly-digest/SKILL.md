---
name: voc-weekly-digest
version: 2.0.0
description: >
  Generates a weekly Voice-of-Customer digest — the primary stakeholder artifact for
  the product council. Reads themes, scores, and bias flags to produce a ranked,
  trended, actionable summary. Tuned for low-N B2B signal: distinct-account counts,
  quarter-to-date trend, and both mention-count and revenue-weighted rankings.
  Triggers: "weekly voc digest", "voc digest", "generate digest"
---

# VoC Weekly Digest

## When to Use
- After running the full agent panel (theme extraction → severity scoring → bias audit)
- At the end of each weekly feedback cycle to produce the stakeholder-facing summary
- When a product leader asks "what are we hearing from clients / the market this week?"
- When preparing the input for a product-council or board prioritization discussion

## When NOT to Use
- Before theme extraction has run — the digest needs populated themes to summarize
- For ad-hoc analysis of a single input — use theme extraction directly
- When you need to investigate a specific theme in depth — read the theme doc instead

## A note on cadence (low-N trend handling)

B2B signal is **lumpy** — a few touches per account per quarter, gated by deal cycles. So:
- The digest runs on the configured `cadence` (default weekly) but reads **trend over a trailing window + quarter-to-date (QTD)**, not week-over-week.
- **Week-over-week % deltas are suppressed below the count floor (5 mentions).** Below the floor, show absolute movement ("2 → 3, +1") and the distinct-account count, never a percentage. A "+50% WoW" on 2→3 mentions is noise and must not appear.
- The headline volume metric is **distinct accounts**, not mention count.

## Input Requirements

| Source | Path | Required? | Purpose |
|--------|------|-----------|---------|
| Theme registry | `themes/_registry.yaml` | Yes | Rankings, scores, counts, distributions, distinct accounts |
| Theme docs | `themes/THM-*.md` | Yes | Summaries, evidence, quotes |
| Bias audit | `audits/bias-audit-*.md` | No | Latest bias flags (digest works without) |
| Prior digest | `digests/digest-*.md` | No | Period + QTD deltas (first digest runs without) |
| Input files | `inputs/*.md` or `examples/inputs/*.md` | Yes | Input count, distinct accounts, channel breakdown |
| Domain config | `CLAUDE.md` | Yes | Channel tiers, personas, `cadence` — breakdowns are config-driven, not hardcoded |

## Generation Steps

### Step 1: Determine Period
- Identify the current ISO week from today's date (`YYYY-Wnn`), and the current quarter (`YYYY-Qn`) for QTD.

### Step 2: Count Inputs (config-driven)
- Count inputs dated within the current period, and the **distinct accounts** they represent.
- Group by channel tier using the tiers defined in CLAUDE.md (do not hardcode channel names) with per-channel detail for whatever channels are present.
- Header format:
  ```markdown
  **[N]** inputs from **[N] distinct accounts** | structured [N] ([per-channel: client-call, discovery, sales-call, win-loss]), semi-structured [N] ([rfp, survey, ticket]), unstructured [N] ([conference-intel, sales-relay, analyst-note])
  ```
- Count total active themes and new themes (first_seen within current period).

### Step 3: Rank Themes (two rankings)
- Read active themes from `_registry.yaml`.
- Produce **two** rankings: by `rice_score` (client-count RICE) and by the revenue-weighted `RICE$`. Unscored themes go to "Emerging Signals."
- Where the two rankings disagree, note it — that gap is the revenue-weighting insight the council needs.

### Step 3b: Assess Signal Quality (B2B)
For each theme, derive from `segment_distribution` (`distinct_accounts`, `by_source`, `by_channel`, `win_loss_present`) and open bias flags:
- **Strong:** ≥3 distinct accounts, majority first-hand, corroborated across 2+ channel tiers, no open concentration/relay flag.
- **Moderate:** 2 distinct accounts, OR a mix of first-hand and relayed signal, OR one open bias flag.
- **Weak:** <2 distinct accounts, OR majority `sales-relay` / second-hand, OR an active single-account-concentration or relay flag.

### Step 4: Render Each Theme

**Full treatment (top 3–5 by RICE and any whose RICE$ rank diverges sharply):**
```markdown
### [rank]. THM-nnn: [canonical name] — RICE [score] · RICE$ [rev-wtd] (Kano: [class])
**Reach:** [N accounts/studies] across **[N] distinct accounts** ([arr mix, e.g., 1 whale, 2 strategic])
**Trend:** [period counts, absolute] · QTD [n] · [trailing-window note]  *(WoW% shown only if ≥ floor)*
**Signal quality:** Strong | Moderate | Weak — [N] first-hand / [N] relayed; [tiers represented]

> "[best quote]" — [Persona], [account]

**Bias flag:** [flag text, or "None — [N] independent accounts, first-hand, across [N] channels."]
**Roadmap status:** [Linked to X / No current owner]
**Recommended action:** [1–2 sentences — what to do this cycle and what to validate before a portfolio bet]
```

**Abbreviated (remaining themes):**
```markdown
### [rank]. THM-nnn: [canonical name] — RICE [score] · RICE$ [rev-wtd] (Kano: [class])
[N] mentions / [N] accounts | [bias flag or "clean"]
```

### Step 5: Emerging Signals
List themes with <3 mentions OR <2 distinct accounts (candidate signals). Format:
```markdown
- **THM-nnn: [name]** — [N] mentions, [N] accounts, [channels]. Candidate signal — needs cross-account corroboration. Watching.
```

### Step 6: Bias Audit Summary
If a bias audit exists for the current period, render its flags as a table:
```markdown
| Flag | Theme | Issue | Action |
|------|-------|-------|--------|
| BA-001 | THM-nnn | [issue] | [action] |
```

### Step 7: Input Gap Analysis (config-driven)
Compare the period's channel/persona mix against the channel-tiers and personas in CLAUDE.md:
- Flag missing channel **tiers** first — e.g., "No win/loss or churned-account signal this period" is a **critical gap** (survivorship).
- Flag missing channels within each tier, and any persona role absent (especially **economic buyer absent** across themes).
- Flag themes that are relay-heavy and recommend converting them to first-hand.
- Recommend sourcing actions mapped to the channel: `win-loss` from sales/deal ops, `analyst-note`/`conference-intel` from market intel, first-hand `client-call`/`discovery` to de-risk relay-heavy themes.

### Step 8: Period & Quarter-to-Date Delta
If a prior digest exists:
```markdown
| Metric | [prior period] | [current period] | QTD | Δ |
|--------|----------------|------------------|-----|---|
| Inputs processed | [n] | [n] | [n] | [absolute; % only if ≥ floor] |
| Distinct accounts | [n] | [n] | [n] | [absolute] |
| Active themes | [n] | [n] | — | [+/-n] |
| Avg RICE (top 5) | [n] | [n] | — | [+/-n] |
| Bias flags | [n] | [n] | — | [+/-n] |
```
Lead with absolute movement and QTD. Show a percentage only when the underlying count is ≥ the floor (5). If no prior digest exists, show current + QTD with "N/A" for deltas.

### Step 9: Assemble and Save

**Frontmatter:**
```yaml
---
type: digest
period: [YYYY-Wnn]
generated: [today's date]
inputs-processed: [N]
distinct-accounts: [N]
themes-active: [N]
themes-new: [N]
bias-flags: [N]
---
```

**File name:** `digest-{year}-W{nn}.md` · **Save to:** `digests/`

## Output Format

```markdown
# VoC Weekly Digest — W[nn] ([date range])

**[N]** inputs from **[N] distinct accounts** | structured [N] (...), semi-structured [N] (...), unstructured [N] (...)
**[N]** active themes | **[N]** new this period | **[N]** bias flags

---

## Top Themes — RICE and Revenue-Weighted

[Full treatment for top themes; note any RICE vs RICE$ rank divergence]

[Abbreviated entries for remaining scored themes]

---

## Emerging / Candidate Signals
[Themes with <3 mentions or <2 distinct accounts]

## Bias Audit Summary
[Flag table from latest audit]

## Input Gap Analysis
[Missing tiers/channels/roles + sourcing recommendations]

## Period & Quarter-to-Date Delta
[Metric comparison table]

---

*Generated by voc-weekly-digest skill. All scores and recommendations are inputs to product decisions, not substitutes for product judgment.*
```

## Verification Checklist

Before saving the digest:
- [ ] All active themes are present (none accidentally omitted)
- [ ] Themes are ranked by RICE, and the revenue-weighted RICE$ ranking is shown; divergences are noted
- [ ] Headline volume metric is **distinct accounts**, not mention count
- [ ] Trend uses absolute counts + QTD; **no WoW% appears on any theme below the count floor (5)**
- [ ] Signal quality (Strong/Moderate/Weak) reflects distinct accounts + first-hand share, not channel-tier ratio alone
- [ ] Channel/persona breakdowns are derived from CLAUDE.md config (no hardcoded channel names)
- [ ] Bias flags from the latest audit appear inline per theme AND in the summary table
- [ ] Emerging/candidate section includes themes with <3 mentions or <2 distinct accounts
- [ ] Input gap analysis flags missing tiers/roles (esp. win/loss and economic-buyer-absent) with sourcing actions
- [ ] Frontmatter period matches the date range
- [ ] File name follows convention: `digest-{year}-W{nn}.md`
- [ ] No theme references a quote that doesn't exist in an input document
