# VoC Synthesizer

A domain-agnostic Voice-of-Customer synthesizer that turns raw qualitative feedback into a defensible, prioritized insight backlog. Multi-agent architecture: skills for single-shot generation, agents for specialist review.

## Doc index

| Folder | Purpose |
|--------|---------|
| `inputs/` | Raw feedback documents (markdown with frontmatter) |
| `themes/` | Persistent theme registry + individual theme docs |
| `digests/` | Weekly/monthly VoC digests |
| `audits/` | Bias audit reports |
| `examples/` | Synthetic reference inputs + sample outputs |
| `.claude/skills/` | Skills (transcript-cleaner, voc-weekly-digest) |
| `.claude/skills/agents/` | Agents (theme-extractor, severity-scorer, bias-auditor) |

## Domain Configuration

```yaml
domain: patient-experience
personas:
  - patient          # Primary voice — person with the health condition
  - caregiver        # Family member / advocate speaking on behalf of patient
  - physician        # Provider perspective on patient experience, treatment friction
  - advocate         # Patient advocacy blogger, community leader, influencer
  - sales-prospect   # Prospect in sales pipeline
channel-tiers:
  structured:          # Full attribution, rich context, low volume
    - patient-call     # 1:1 patient call transcripts
    - physician-call   # Provider perspective calls
    - sales-call       # Sales/demo call notes
  semi-structured:     # Some attribution, moderate context
    - nps              # NPS survey verbatim responses
    - ticket           # Support ticket descriptions
    - interview        # Discovery or usability interview transcripts
  unstructured:        # Public, anonymous, high volume, weak attribution
    - tiktok           # Short-form video comments, public
    - instagram        # Captions + comments, public
    - patient-advocacy-blog  # Long-form, curated, partially pre-synthesized
severity-levels:
  - low
  - medium
  - high
  - critical
kano-classes:
  - basic           # Absence causes dissatisfaction; presence expected
  - performance     # More is better, linearly
  - delighter       # Unexpected; absence is fine, presence delights
  - indifferent     # No impact either way
```

To adapt for a different domain, change the personas, channel-tiers, and domain name above. Skills and agents read these values at runtime.

## Skills & Agent Triggers

### Skills

| Skill | Triggers | Input | Output |
|-------|----------|-------|--------|
| `transcript-cleaner` | "clean transcript", "clean call notes", "clean social post", "clean blog post" | Raw transcript/post/blog text | Speaker-labeled, redacted markdown with frontmatter |
| `voc-weekly-digest` | "weekly voc digest", "voc digest" | `themes/` + prior digests | Markdown digest with rankings, WoW deltas, bias flags |

### Agents

| Agent | Triggers | Input | Output |
|-------|----------|-------|--------|
| `theme-extractor` | "extract themes", "run theme extraction" | `inputs/` + `themes/_registry.yaml` | Updated registry + theme docs |
| `severity-scorer` | "score themes", "run severity scoring" | `themes/` directory | Kano classifications + RICE scores |
| `bias-auditor` | "audit bias", "run bias audit" | `themes/` + `inputs/` metadata | Bias audit report with flags |

### Full Panel Run

Trigger: "run voc panel", "synthesize feedback"

Execution order (sequential):
1. Theme Extractor — process unprocessed inputs, update registry
2. Severity Scorer — score/re-score themes with new data
3. Bias Auditor — audit the updated theme set
4. VoC Weekly Digest — generate the digest artifact

## Document Conventions

### Frontmatter schema

Every document includes YAML frontmatter:

| Field | Required | Values | Purpose |
|-------|----------|--------|---------|
| type | Yes | input, theme, digest, bias-audit | Artifact classification |
| status | Themes only | active, merged, split, retired | Theme lifecycle |
| processed | Inputs only | true, false | Whether theme extractor has processed this input |

**Required fields by type:**

| Type | Required Fields |
|------|----------------|
| `input` | type, channel, persona, date |
| `theme` | type, theme-id, status, canonical-name, first-seen |
| `digest` | type, period, generated, inputs-processed |
| `bias-audit` | type, period, generated, themes-audited |

### File naming

Kebab-case, no spaces:
- Inputs: `{channel}-{date}-{nnn}.md` — e.g., `patient-call-2026-04-15-001.md`
- Themes: `THM-{nnn}.md` — e.g., `THM-001.md`
- Digests: `digest-{year}-W{nn}.md` — e.g., `digest-2026-W18.md`
- Audits: `bias-audit-{year}-W{nn}.md` — e.g., `bias-audit-2026-W18.md`

### ID schemes

- `THM-nnn` — Theme. Sequential, never reused.
- `BA-nnn` — Bias audit finding. Per-report, resets each week.
- `MP-nnn` — Merge proposal. Per-extraction-run.

### Cross-references

Use: `(see THM-001 in themes/THM-001.md)` or `[THM-001](themes/THM-001.md)`.

## Theme Registry

The source of truth for all theme metadata is `themes/_registry.yaml`. See the file header for schema documentation.

**Registry rules:**
- IDs are sequential (`THM-001`, `THM-002`, ...) and never reused
- Merges: keep lower ID as `active`, set higher ID to `merged`, update `merged_from`
- Splits: keep original as `split`, create new IDs, set `split_from`
- `weekly_counts` uses ISO 8601 week numbers
- `linked_quotes` caps at 10 per theme; prefer diversity across clients/personas

## Related

- **[SaMD Reviewers](https://github.com/mc-barnes/samd-reviewers)** — FDA regulatory reviewer agents for Claude Code (regulatory, clinical, QA, safety, cybersecurity). Same SaMD team audience, different workflow — reviewers assess your docs against standards, VoC agents synthesize your customer feedback.

## Boundaries

### Always
- Require frontmatter on all input documents — reject inputs without required fields
- Preserve theme ID stability — never reuse or reassign IDs
- Cite evidence (verbatim quotes with source attribution) for every theme
- Surface bias flags before they influence prioritization
- Generate all artifacts as markdown (human-readable, git-diffable)
- Keep the registry as the single source of truth for theme metadata

### Ask First
- Before merging themes (extractor proposes, human confirms)
- Before retiring a theme (may resurface later)
- Before changing a Kano classification (has downstream RICE impact)
- Before acting on a bias-flagged theme (flag is advisory, not a veto)

### Never
- Auto-merge themes without human review
- Use real PHI/PII in example inputs or test fixtures
- Hardcode domain-specific terms in skills/agents (use domain config above)
- Treat RICE scores as decisions (they're inputs to decisions)
- Delete input documents after processing (mark `processed: true`, keep the source)
- Generate synthetic quotes — all quotes must trace to an actual input document

# currentDate
Today's date is 2026-05-02.
