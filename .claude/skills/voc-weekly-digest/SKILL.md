---
name: voc-weekly-digest
version: 2.0.0
description: >
  Generates a weekly Voice-of-Customer digest — the primary stakeholder artifact.
  Reads themes, scores, and bias flags to produce a ranked, trended, actionable
  summary with week-over-week deltas.
  Triggers: "weekly voc digest", "voc digest", "generate digest"
---

# VoC Weekly Digest

## When to Use
- After running the full agent panel (theme extraction → severity scoring → bias audit)
- At the end of each weekly feedback cycle to produce the stakeholder-facing summary
- When a product leader asks "what are we hearing from patients this week?"
- When a product leader asks "what are patients telling us this week?"

## When NOT to Use
- Before theme extraction has run — the digest needs populated themes to summarize
- For ad-hoc analysis of a single input — use theme extraction directly
- When you need to investigate a specific theme in depth — read the theme doc instead

## Input Requirements

The digest reads from these sources (all must exist):

| Source | Path | Required? | Purpose |
|--------|------|-----------|---------|
| Theme registry | `themes/_registry.yaml` | Yes | Theme rankings, scores, counts, distributions |
| Theme docs | `themes/THM-*.md` | Yes | Summaries, evidence, quotes for each theme |
| Bias audit | `audits/bias-audit-*.md` | No | Latest bias flags (digest works without, but flags won't appear) |
| Prior digest | `digests/digest-*.md` | No | WoW delta calculation (first digest runs without) |
| Input files | `inputs/*.md` or `examples/inputs/*.md` | Yes | Total input count and channel breakdown |

## Generation Steps

### Step 1: Determine Period
- Identify the current ISO week from today's date
- Format: `YYYY-Wnn` (e.g., `2026-W18`)
- Date range: Monday through Sunday of that week

### Step 2: Count Inputs
- Count all input documents with dates falling within the current period
- Group counts by channel tier (structured, semi-structured, unstructured) with per-channel detail
- Header format:
  ```markdown
  **[N]** inputs processed | **[N]** structured ([N] patient calls, [N] physician calls, [N] sales calls), **[N]** semi-structured ([N] NPS, [N] ticket), **[N]** unstructured ([N] TikTok, [N] Instagram, [N] blogs)
  ```
- Count total active themes and new themes (first_seen within current period)

### Step 3: Rank Themes
- Read all active themes from `_registry.yaml`
- Sort by `rice_score` descending (null/unscored themes go to "Emerging Signals")
- Top themes get full treatment; lower-ranked themes get abbreviated entries

### Step 3b: Assess Signal Quality
For each theme, calculate the structured vs. unstructured evidence ratio from `segment_distribution.by_channel_tier` in the theme's registry entry:
- **Strong:** >=50% of mentions from structured channels, OR mentions from 2+ channel tiers with no single-source amplification flags
- **Moderate:** 25-50% from structured channels, OR mentions from 2+ channel tiers but with an amplification bias flag
- **Weak:** <25% from structured channels, OR single-source amplification flag is active on this theme

Attach the signal quality label to each theme before rendering.

### Step 4: Render Each Theme

For each ranked theme, include:

**Full treatment (top 3-5 themes):**
```markdown
### [rank]. THM-nnn: [canonical name] — RICE [score] (Kano: [class])
**Trend:** [W-3]: [n] → [W-2]: [n] → [W-1]: [n] → **[W0]: [n]** ([+/-X% WoW]) | **[total] total mentions**
**Signal quality:** Strong | Moderate | Weak
- Structured evidence: [N] patient calls, [N] physician calls (assessment)
- Unstructured evidence: [N] TikTok comments on [N] posts, [N] Instagram (assessment)

> "[best quote]" — [Persona], [Client]

**Bias flag:** [flag text, or "None — balanced signal across N clients and N channels."]
**Roadmap status:** [Linked to X / No current owner]
**Recommended action:** [1-2 sentences — what to do this sprint and next quarter]
```

**Abbreviated (remaining themes):**
```markdown
### [rank]. THM-nnn: [canonical name] — RICE [score] (Kano: [class])
[total] mentions | [+/-X% WoW] | [bias flag or "clean"]
```

### Step 5: Emerging Signals
List themes with <3 mentions or no RICE score. Format:
```markdown
- **THM-nnn: [name]** — [N] mentions, [channels]. Too early to score. Watching.
```

### Step 6: Bias Audit Summary
If a bias audit exists for the current period, render the flags as a summary table:
```markdown
| Flag | Theme | Issue | Action |
|------|-------|-------|--------|
| BA-001 | THM-nnn | [issue] | [action] |
```

### Step 7: Input Gap Analysis
Check which channel tiers and individual channels are MISSING from the current period's inputs:
- Compare actual channel distribution against the full channel-tiers list in CLAUDE.md domain config
- Flag missing channel TIERS first — e.g., "No structured channel inputs this period — all evidence is unstructured" is a **critical gap**
- Flag missing channels within each tier — e.g., "Semi-structured tier present (NPS) but missing: ticket, interview"
- Flag any channel with 0 inputs as "missing"
- Recommend sourcing actions: patient-call from CS team, physician-call from medical affairs, TikTok/Instagram from social listening tool, patient-advocacy-blog from community manager

### Step 8: Week-over-Week Delta
If a prior digest exists, calculate:
```markdown
| Metric | [prior week] | [current week] | Delta |
|--------|--------------|----------------|-------|
| Inputs processed | [n] | [n] | [+/-n%] |
| Active themes | [n] | [n] | [+/-n] |
| Avg RICE (top 5) | [n] | [n] | [+/-n%] |
| Bias flags | [n] | [n] | [+/-n] |
```

If no prior digest exists, show current period only with "N/A" for prior and delta.

### Step 9: Assemble and Save

**Frontmatter:**
```yaml
---
type: digest
period: [YYYY-Wnn]
generated: [today's date]
inputs-processed: [N]
themes-active: [N]
themes-new: [N]
bias-flags: [N]
---
```

**File name:** `digest-{year}-W{nn}.md`
**Save to:** `digests/`

## Output Format

The complete digest follows this structure:

```markdown
# VoC Weekly Digest — W[nn] ([date range])

**[N]** inputs processed | **[N]** structured ([N] patient calls, [N] physician calls, [N] sales calls), **[N]** semi-structured ([N] NPS, [N] ticket), **[N]** unstructured ([N] TikTok, [N] Instagram, [N] blogs)
**[N]** active themes | **[N]** new this week | **[N]** bias flags

---

## Top Themes by RICE Score

[Full treatment for top 3-5 themes — includes signal quality indicator, separated by ---]

[Abbreviated entries for remaining scored themes]

---

## Emerging Signals
[Unscored themes with <3 mentions]

## Bias Audit Summary
[Flag table from latest audit]

## Input Gap Analysis
[Missing channel tiers, missing channels within tiers, and sourcing recommendations]

## Week-over-Week Delta
[Metric comparison table]

---

*Generated by voc-weekly-digest skill. All scores and recommendations are inputs to product decisions, not substitutes for product judgment.*
```

## Verification Checklist

Before saving the digest:
- [ ] All active themes are present (none accidentally omitted)
- [ ] Themes are ranked by RICE score descending
- [ ] Trend lines show correct weekly counts from registry data
- [ ] WoW percentage calculations are mathematically correct
- [ ] Bias flags from the latest audit appear inline per theme AND in the summary table
- [ ] Emerging signals section includes all unscored themes
- [ ] Signal quality indicator (Strong/Moderate/Weak) present for each theme in full treatment
- [ ] Header shows channel tier breakdown (structured/semi-structured/unstructured)
- [ ] Input gap analysis correctly identifies missing channel tiers and missing channels within tiers
- [ ] Frontmatter period matches the date range
- [ ] File name follows convention: `digest-{year}-W{nn}.md`
- [ ] No theme references a quote that doesn't exist in an input document
