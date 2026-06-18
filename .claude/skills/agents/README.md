# VoC Synthesizer — Agent Index

Specialist agents for Voice-of-Customer synthesis. Each agent has deep domain expertise in one aspect of qualitative analysis. They review and process data — they do not generate raw content.

## Agents

| Agent | Version | Domain | Triggers |
|-------|---------|--------|----------|
| `theme-extractor` | 2.0.0 | Qualitative thematic analysis | "extract themes", "run theme extraction", "process inputs" |
| `severity-scorer` | 2.0.0 | Prioritization (Kano + RICE) | "score themes", "run severity scoring", "prioritize themes" |
| `bias-auditor` | 2.0.0 | Research methodology / bias detection | "audit bias", "run bias audit", "check for bias" |

## Scope Boundaries

Each agent owns a distinct phase of the synthesis pipeline. No overlap.

| Phase | Owner | Reads | Writes |
|-------|-------|-------|--------|
| Theme identification & deduplication | **theme-extractor** | `inputs/`, `themes/_registry.yaml` | `themes/_registry.yaml`, `themes/THM-*.md`, input frontmatter (`processed: true`) |
| Kano classification + RICE scoring | **severity-scorer** | `themes/_registry.yaml`, `themes/THM-*.md` | `themes/_registry.yaml` (scores), `themes/THM-*.md` (score sections) |
| Bias detection & sample analysis | **bias-auditor** | `themes/_registry.yaml`, `inputs/` frontmatter (incl. `account`, `arr-context`, `source-firsthand`) | Nothing — read-only. Outputs to `audits/` |

**Key boundary:** The bias-auditor never modifies theme data. It reads and reports. The severity-scorer reads bias flags to adjust confidence, but the auditor itself does not write scores.

## Orchestration: Full Panel Run

Trigger: "run voc panel" or "synthesize feedback"

Execution order (sequential — each step depends on the prior):

```
1. theme-extractor    Process unprocessed inputs → update registry + theme docs
         │
         ▼
2. severity-scorer    Score/re-score themes with Kano + RICE (incl. cross-channel corroboration)
         │
         ▼
3. bias-auditor       Audit theme set + input composition for bias (7 B2B checks)
         │
         ▼
4. voc-weekly-digest  Generate stakeholder digest with signal quality indicators (skill, not agent)
```

**Why sequential:** The scorer needs themes from step 1. The auditor needs both themes and scores. The digest needs everything.

## Artifact Routing

| Input Type | Primary Agent | Notes |
|------------|--------------|-------|
| Client / account call transcripts | theme-extractor | After transcript-cleaner prepares them |
| Discovery / use-case scoping calls | theme-extractor | Requires valid frontmatter |
| Sales / demo call notes | theme-extractor | Requires valid frontmatter |
| Win/loss interviews | theme-extractor | Critical for survivorship — sets `win_loss_present` |
| RFP / feasibility requests | theme-extractor | After transcript-cleaner Document mode |
| Survey / NPS verbatims | theme-extractor | Process in batch |
| Delivery / support tickets | theme-extractor | Requires valid frontmatter |
| Conference / analyst intel | theme-extractor | Attribution-limited; persona `unknown`, no `account` |
| Sales-relayed asks | theme-extractor | `source-firsthand: false`; discounted by the auditor |
| Populated theme registry | severity-scorer | After extraction |
| Scored themes | bias-auditor | After scoring |

## Output Format Summary

**Theme Extractor:** Theme Extraction Report — new themes, updated themes, merge proposals, processing summary.

**Severity Scorer:** Severity Scoring Report — Kano classification table, RICE prioritization table with rankings, scoring notes. Includes cross-account corroboration boosts and a revenue-weighted RICE$ variant for portfolio/board pitches.

**Bias Auditor:** Bias Audit Report — verdict (CLEAN / BIAS FLAGS RAISED), numbered findings (BA-nnn) across 7 B2B checks (single-account concentration, recency/deal-cycle, account-count, persona imbalance, sales-relay, win/loss asymmetry, confirmation), sample composition table, "What Looks Sound" section.

See each agent's `SKILL.md` for full output format specifications.

---

*All agent outputs are AI-generated recommendations. Theme assignments, scores, and bias flags must be validated by a human before driving product decisions.*
