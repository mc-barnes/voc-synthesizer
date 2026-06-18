# Thematic Analysis for VoC Synthesis

Reference methodology adapted from Braun & Clarke (2006) reflexive thematic analysis, modified for B2B product Voice-of-Customer contexts where speed and actionability matter more than academic rigor, and where N is low and high-value.

## The 6 Phases (Adapted)

### Phase 1: Familiarization
Read the input documents. Note initial impressions, recurring asks, where signal is first-hand vs. relayed. Do not assign themes yet.

In VoC context: read all unprocessed inputs in a single pass before making any theme assignments. This prevents anchoring on the first few documents (or the loudest account).

### Phase 2: Initial Code Generation
Mark segments of text that capture a distinct ask, need, blocker, or experience. A single input may generate multiple codes.

**Code = a verbatim or near-verbatim segment tied to a client need, blocker, or evaluation criterion.**

Examples:
- "we can't run the survival analysis without a reliable death date" → code: mortality linkage gap
- "the monthly refresh lands about six weeks after close" → code: delivery latency
- "your data dictionary is three years out of date" → code: provenance documentation gap

### Phase 3: Theme Construction
Group related codes into candidate themes. A theme captures a pattern of shared meaning across multiple inputs.

**Theme ≠ topic.** A topic is a subject area ("EHR data"). A theme is a pattern of meaning ("clients can't run oncology survival studies because the data lacks a validated mortality linkage").

Good themes:
- Describe a client job-to-be-done or blocker, not just a data asset
- Are supported by multiple codes from different inputs (ideally different accounts)
- Have a clear "so what" — they connect to a product or revenue decision

Bad themes:
- Too broad: "clients want better data" (no actionable signal)
- Too narrow: "one analyst at one account couldn't find a field in the data dictionary" (single data point)
- Topic-only: "EHR depth" (no pattern of meaning)

### Phase 4: Theme Review
Check each candidate theme against the evidence:
- Does the theme have support from at least 3 inputs, ideally from 2+ distinct accounts? (Below that = emerging/candidate signal, not a confirmed theme)
- Are the grouped codes actually about the same underlying issue?
- Should any theme be split (it's actually two distinct issues)?
- Should any themes merge (they're the same issue from different angles)?

### Phase 5: Theme Definition
Write a canonical name and 2-3 sentence summary for each theme. The name should be specific enough to distinguish from related themes.

**Naming convention:** `{subject} {problem pattern}`
- Good: "Mortality / death-index linkage gap"
- Good: "Specialty-pharmacy dispensing linkage"
- Bad: "Data issues" (too vague)
- Bad: "Northwind asked about mortality on May 12" (too specific — that's an event, not a theme)

### Phase 6: Registry Update
Map confirmed themes to the persistent registry. This is where VoC synthesis diverges from academic thematic analysis — themes persist across analysis cycles, and the registry carries the account/source rollups the bias-auditor reads.

---

## Deduplication Heuristics

When matching a new code against existing themes, check:

1. **Same root cause?** Two asks that stem from the same data gap belong to the same theme, even if the surface symptoms differ.
   - "we get different death dates from two feeds" + "the mortality flag disagrees with the obituary linkage" → same theme (inconsistent mortality linkage)

2. **Same client job-to-be-done?** Two asks that express the same underlying need belong to the same theme.
   - "we need to tie claims to EHR per patient" + "we need a longitudinal record across sources" → same theme (claims-to-EHR patient-record linkage)

3. **Same data asset?** This is the weakest heuristic — use only as a tiebreaker. Two asks about the same dataset may be different themes if the root cause or job differs.
   - "the lab feed is incomplete" vs. "the lab feed has the wrong units" → different themes despite the same asset

**When in doubt, keep separate.** It's easier to merge themes later than to split them. Premature merging loses signal.

## Merge Criteria

Propose a merge when:
- Two themes have >70% code overlap (most quotes could belong to either theme)
- The canonical names are near-synonyms when you strip the specifics
- Addressing one theme would necessarily address the other

Do NOT merge when:
- Themes share a data asset but differ in root cause
- Themes are raised by different client roles (even if the ask sounds similar)
- One theme is a subset of another but has distinct actionability (keep the subset as a related theme)

**Merges are always proposals.** Set the merge proposal in the extraction report and let the human confirm.

## Quote Selection Criteria

When selecting representative quotes for a theme (max 10 per theme):

1. **Diversity first:** Prefer quotes from different accounts, personas, and channels over multiple quotes from the same source
2. **Specificity:** Prefer quotes that are specific ("the refresh lands six weeks after close") over vague ("delivery is slow")
3. **Business stakes:** Include at least one quote that conveys the stakes — a blocked study, a stalled deal, a lost deal
4. **Recency:** When all else is equal, prefer more recent quotes
5. **Attribution:** Every quote must include: input file path, line number, persona, account, channel, date

## Semantic vs. Latent Themes

- **Semantic themes** are explicitly stated: "we need a death-index linkage" → mortality linkage theme
- **Latent themes** are inferred from patterns: multiple accounts quietly descope oncology survival studies → theme about survival-analysis blockers (even if nobody names mortality directly)

For VoC synthesis, prioritize semantic themes. Latent themes require higher evidence bars (5+ inputs showing the pattern) and should be flagged as interpretive in the theme summary.
