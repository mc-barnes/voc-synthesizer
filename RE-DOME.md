# RE-DOME: voc-synthesizer → B2B life-science VOC

**Status:** spec for a fresh session — execute, don't re-derive
**Date:** 2026-06-17
**Repo:** `/Users/Sterdb/voc-synthesizer`
**Effort:** Medium (touches 5 components + examples). This doc IS the spec — go straight to build.

---

## 0. Why (context for a cold session)

This repo is a working, domain-agnostic Voice-of-Customer synthesizer (skills generate, agents review, a theme registry persists state, a weekly digest is the output artifact). It is currently configured for a **patient-experience / consumer-social** domain (patient/caregiver personas; TikTok/Instagram/advocacy-blog channels).

It needs to be **re-domed for a B2B life-science RWD context**: the owner is an incoming Principal PM in Inovalon's Real World Data & Insights BU. That BU packages de-identified real-world data (closed claims, open claims, EHR) and sells it to **life-science clients** (pharma/biotech HEOR & RWE teams). VOC here means synthesizing signal from **client calls, sales/discovery, RFP/feasibility requests, win-loss, conference intel, and sales-relayed asks** — to find and defend data-product bets pitched to a product council and the board.

**Reuse the architecture and data model as-is. Re-skin the domain, replace the examples, and re-tune the review logic (especially bias-auditor).**

---

## 1. Key finding driving the work

The "domain-agnostic" claim holds at the **schema layer** (registry, frontmatter, channel-tiers are config-driven) but is **violated in the agent prompts** — they hardcode patient-experience / consumer-social assumptions:
- `bias-auditor` Check 6 hardcodes TikTok/Instagram/advocacy-blog demographics; Check 7 hardcodes social engagement medians (50K TikTok / 10K IG); persona背景 = "patient experience feedback programs."
- `theme-extractor` background = "patient experience, digital health"; example theme = "Urgent care coverage confusion."
- `transcript-cleaner` has social-mode / blog-mode (TikTok/IG/blog).

So this is prompt surgery on 3 of 5 components + a bias-taxonomy rethink — **not** a one-block config edit.

---

## 2. New domain config (replace the block in `CLAUDE.md`)

```yaml
domain: rwd-life-science-data-products
personas:
  - heor-researcher        # Health economics & outcomes research lead at a pharma/biotech client
  - rwe-scientist          # Real-world evidence scientist designing/running studies
  - data-buyer             # Data licensing / procurement decision-maker (economic buyer)
  - data-science-champion  # Client-side data scientist/analyst who evaluates fit (technical champion)
  - medical-affairs        # Medical affairs / epidemiology stakeholder
  - internal-sales         # Internal sales/SDR/solution consultant relaying client needs
  - market-analyst         # Conference / KOL / industry-analyst market intel
channel-tiers:
  structured:              # Full attribution, rich context, low volume
    - client-call          # 1:1 client / account calls
    - discovery            # Discovery / use-case scoping calls
    - sales-call           # Sales / demo calls with prospects
    - win-loss             # Win/loss interviews
  semi-structured:         # Some attribution, moderate context
    - rfp                  # RFP / feasibility request (use-case + data ask)
    - survey               # Client survey / NPS verbatim
    - ticket               # Delivery / support escalation
  unstructured:            # Lower attribution / second-hand / market
    - conference-intel     # Conference notes, booth conversations, panels
    - sales-relay          # Sales-team-relayed asks (second-hand, optimism-prone)
    - analyst-note         # Industry analyst / KOL commentary
severity-levels: [low, medium, high, critical]
kano-classes: [basic, performance, delighter, indifferent]
```

Also: update `CLAUDE.md`'s frontmatter date (currently `2026-05-02`) and any patient-experience prose in the doc index / boundaries.

---

## 3. Per-component change list

| Component | Lift | Changes |
|---|---|---|
| `CLAUDE.md` domain config | Easy | Replace block per §2; rewrite the patient-experience framing in prose |
| `examples/` | Replace | New synthetic B2B fixtures per §6 (delete patient-social inputs/themes/digest/audit) |
| `.claude/skills/agents/bias-auditor/SKILL.md` | **Heaviest** | Replace the 8-check taxonomy with the B2B taxonomy in §4; rewrite persona背景; drop social-engagement references; `references/response-bias.md` keep but add B2B/sales-bias notes |
| `.claude/skills/transcript-cleaner/SKILL.md` | Medium | Drop social-mode/blog-mode; add sales-call / discovery / RFP / win-loss orientation; redaction now means **no real client names / PII** |
| `.claude/skills/agents/severity-scorer/SKILL.md` | Medium | Reinterpret RICE for data products per §5; keep Kano |
| `.claude/skills/agents/theme-extractor/SKILL.md` | Light | Swap persona背景 + example theme; thematic-analysis method is universal — keep `references/thematic-analysis.md` |
| `.claude/skills/voc-weekly-digest/SKILL.md` | Light | Persona/channel breakdowns re-domain via config; format reusable |

Preserve: registry schema, ID schemes, panel order (extract → score → audit → digest), human-in-the-loop merges, output formats.

---

## 4. B2B bias taxonomy (replace bias-auditor's 8 checks)

Keep the structure (finding-format / risk / recommendation), change the checks. B2B VOC is **low-N, high-value** — bias the engine accordingly.

**Keep & adapt:**
1. **Single-account concentration** — >50% of a theme's mentions from one client/account. Risk: one account's idiosyncratic need read as market-wide. Rec: require corroboration from 2+ independent accounts.
2. **Recency / single-deal-cycle** — >X% of mentions from the most recent period or one deal. Risk: a live deal's asks treated as durable strategy.
3. **Account-count sample size** — count **distinct accounts**, not mentions. <3 accounts = low confidence regardless of mention volume.
4. **Role/persona imbalance** — champion vs economic-buyer vs end-user-researcher skew. Risk: a theme loved by data-science champions but never raised by economic buyers won't convert to revenue.

**Drop (consumer-only):** platform-demographic bias, viral amplification, single-source-social amplification.

**Add (B2B-specific):**
5. **Sales-relay / optimism bias** — theme sourced mainly via `sales-relay` (second-hand). Risk: "we'd close if you had X" is optimism-prone. Rec: discount vs first-hand client signal; seek direct client confirmation.
6. **Revenue-weighting blindness** — mention-count ranking ignores $ at stake. Flag when a high-mention theme is small accounts while a low-mention theme is whale/strategic accounts. Rec: show a revenue-weighted view alongside mention-count.
7. **Win/loss asymmetry** — signal only from active prospects/clients, none from churned/lost. Risk: survivorship bias. Rec: source win-loss/churn interviews.
8. **Confirmation / strategic bias** — theme conveniently supports a pre-decided bet (e.g., the EHR-data push). Rec: flag for independent corroboration before it anchors the roadmap.

(Optional input field to support #5/#6: add `account`, `arr-context`, and `source-firsthand: true|false` to the input frontmatter schema.)

> **Build note (post-implementation, verified at UAT 2026-06-18):** the shipped bias-auditor has **7** checks, not 8 — the proposed #6 "revenue-weighting blindness" was moved to the **severity-scorer's revenue-weighted RICE$** (§5), where revenue weighting belongs (the auditor reports `arr-context` composition but does not re-rank). Final 7: 1 single-account concentration · 2 recency/deal-cycle · 3 account-count · 4 role/persona imbalance · 5 sales-relay · 6 win/loss asymmetry · 7 confirmation/strategic.

---

## 5. RICE for data products (severity-scorer)

- **Reach** = number/size of life-science clients or studies the data asset would serve (or addressable market segment) — not end-user count.
- **Impact** = strategic + revenue impact + right-to-win.
- **Confidence** = signal quality: cross-account corroboration, first-hand vs sales-relay — **fed by the bias-auditor**.
- **Effort** = data acquisition + curation + linkage + clinical-informatics feasibility — **not eng sprints** (later: fed by a `data-feasibility` skill).
- Add a **revenue-weighted RICE variant** for portfolio/board pitches.

---

## 6. New example set (replace `examples/`)

~15–20 synthetic B2B inputs across the new channels/personas, seeded to produce known themes AND known biases (so the re-tuned auditor has something to catch). All synthetic — **no real client names or PII.**

Seed themes (suggested): linkable mortality/death-index data · oncology EHR depth · faster monthly delivery · data quality/provenance ("prove it's high quality") · lab-value completeness · specialty-pharmacy linkage · claims↔EHR patient-record linkage.

Seed biases: one whale account dominating a theme (single-account concentration) · a `sales-relay`-only theme (relay bias) · a theme with high mentions but only small accounts (revenue-weighting) · a gap with zero churned-account signal (win/loss asymmetry).

Regenerate `examples/themes/_registry.yaml`, one example digest, and one example bias audit from these inputs.

---

## 7. Acceptance criteria

> **UAT status — 2026-06-18, branch `redome-b2b`:** PASS with fixes. Per-criterion: **1** ✅ · **2** ✅ (tiktok/instagram/caregiver = 0 in `.claude/`; "patient" appears only in RWD patient-level-data senses) · **3** ✅ (auditor ships **7** checks — see §4 build note; revenue-weighting surfaces via the scorer's RICE$, not an auditor flag) · **4** ✅ (Reach is unanchored — punch-list P1-4) · **5** ⚠️ credible & self-consistent, gated on the P0 fixes (quote line-anchors; cross-tier confidence rule) before final council use · **6** ✅. Full scorecard, evidence, and prioritized punch list → [UAT-RESULTS.md](UAT-RESULTS.md).

1. `CLAUDE.md` domain config is B2B life-science; no patient-experience terms remain in prose.
2. `grep -ri "tiktok\|instagram\|patient\|caregiver"` over `.claude/` returns nothing load-bearing (only generic/method references).
3. bias-auditor emits the 7 B2B checks; running the panel on the new examples raises the seeded biases (single-account, relay, revenue-weighting, win/loss).
4. severity-scorer's RICE rationale reflects data-product Reach/Effort.
5. The example digest reads as a credible artifact to present to a product council.
6. No real client names / PII in any example.

---

## 8. Build order

1. `CLAUDE.md` domain config (§2) + frontmatter schema additions (§4 optional fields)
2. New synthetic examples (§6) — needed to test everything else
3. bias-auditor rewrite (§4) — the core re-tune
4. severity-scorer (§5)
5. transcript-cleaner (§3)
6. theme-extractor + voc-weekly-digest (light)
7. End-to-end panel run on examples → verify §7

---

## 9. Boundaries (preserve + add)

Keep: cite evidence (verbatim + attribution) for every theme · no synthetic quotes · registry is source of truth · bias flags are advisory, not vetoes · ask before merge/retire/reclassify · don't hardcode domain terms (use config).
Add: **no real client names, account identifiers, or PII** in examples or fixtures — synthetic only.

---

## Execute prompt (paste into a fresh session)

```
Open /Users/Sterdb/voc-synthesizer and read RE-DOME.md. Execute the re-dome of the
VOC synthesizer from patient-experience to B2B life-science per that spec, in the
build order in §8. Start with the CLAUDE.md domain config and the new synthetic
examples, then the bias-auditor rewrite. Show me the new domain config and the
bias-auditor check list before doing the lighter components. Don't invent real
client names — synthetic only.
```
