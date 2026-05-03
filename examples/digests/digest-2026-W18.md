---
type: digest
period: 2026-W18
generated: 2026-05-02
inputs-processed: 25
themes-active: 7
themes-new: 2
bias-flags: 4
---

# VoC Weekly Digest — W18 (Apr 28 -- May 2, 2026)

**25** inputs processed | **11** structured (6 patient calls, 3 physician calls, 2 sales calls), **2** semi-structured (1 NPS, 1 ticket), **12** unstructured (5 TikTok, 4 Instagram, 3 blogs)
**7** active themes | **2** new this week (THM-006, THM-007) | **4** bias flags

---

## Top Themes by RICE Score

### 1. THM-001: Medication side effect anxiety — RICE 750 (Kano: Basic)
**Trend:** W14: 1 → W15: 0 → W16: 0 → **W17: 6** (+500% from W14 baseline) | **7 total mentions**
**Signal quality:** Weak
- Structured evidence: 1 patient call (detailed side effect counseling gap, pre-dates viral moment)
- Unstructured evidence: 5 TikTok comments on 1 viral post (850K views, tiktok-viral-sideeffects-001) + 1 Instagram post referencing the same TikTok

> "No, that's the thing. The doctor spent maybe three minutes with me, wrote the script, and said 'take this once a day.' Nobody mentioned anything about side effects. I only found out these were common side effects because I googled it myself." — Patient, patient-call

**Bias flag:** BA-001 — Single-source amplification: 5 of 6 social mentions trace to 1 viral TikTok (850K views). BA-002 — Platform bias: 86% from unstructured channels. See audit for details.
**Roadmap status:** No current owner
**Recommended action:** Cross-validate with structured channels before roadmap commitment. Schedule 3-5 patient calls specifically targeting medication onboarding experience. If structured signal corroborates, prioritize side effect communication workflow improvements. Do not build based on viral social signal alone — the 1 patient call from W14 suggests the issue is real, but the magnitude is uncertain.

---

### 2. THM-002: Appointment scheduling friction — RICE 675 (Kano: Performance)
**Trend:** W14: 1 → W15: 3 → W16: 1 → **W17: 1** (stable, 4-week consistency) | **6 total mentions**
**Signal quality:** Strong
- Structured evidence: 2 patient calls (scheduling failure narratives), 2 sales calls (practice-level operational perspective from Lakeview Medical Group and Midwest Family Health Partners)
- Semi-structured evidence: 1 support ticket (reproducible portal bug, TKT-2026-04-22-0847)
- Unstructured evidence: 1 Instagram post (chronic illness context)

> "I'm not blaming you personally, but this system is broken. The app doesn't work, the phone doesn't work, and when I finally get through, there's nothing available. Something has to change." — Patient, patient-call

**Bias flag:** None — balanced signal across 3 channel tiers, 2 personas, and 4 weeks. Highest-confidence theme in the registry.
**Roadmap status:** No current owner. Two sales prospects are evaluating alternatives due to scheduling failures — competitive pressure signal.
**Recommended action:** Investigate the portal bug reported in TKT-2026-04-22-0847 this sprint — it is a reproducible, high-impact defect. Longer term, evaluate automated rescheduling workflows and patient-facing waitlist as product investments. The sales-call signal provides direct revenue linkage.

---

### 3. THM-003: Insurance pre-authorization delays — RICE 338 (Kano: Basic)
**Trend:** W15: 1 → **W16: 4** (+300% WoW) | **5 total mentions**
**Signal quality:** Moderate
- Structured evidence: 2 physician calls (quantitative turnaround time data: 4.1 → 9.3 day average, specific clinical cases)
- Unstructured evidence: 2 Instagram posts (patient and caregiver emotional narratives), 1 CaregiverVoices blog (survey data from 340 caregivers)

> "This is a straightforward imaging request for a clinical finding that any orthopedist would order on. There is no ambiguity. Yet we're sitting here two weeks later waiting for a non-clinician at the insurance company to rubber-stamp what I already know is necessary." — Physician, physician-call

**Bias flag:** None — mentions from 4 personas (physician, patient, caregiver, advocate), 3 channels, 2 channel tiers. Notably strong persona diversity.
**Roadmap status:** No current owner
**Recommended action:** Evaluate peer-to-peer review pathway implementation for urgent imaging requests (specifically requested by physician-call-2026-04-07). The physician data showing systemic turnaround time degradation (4.1 → 9.3 days YoY) provides an operational metric to anchor improvement targets.

---

### 4. THM-005: Telehealth quality concerns — RICE 150 (Kano: Performance)
3 mentions | W16-W17 only (new signal) | **Bias flag: BA-004 — recency, all W16-W17, monitor 2 weeks**

### 5. THM-004: Caregiver burnout / support gap — RICE 50 (Kano: Performance)
3 mentions | intermittent W14-W16 | **Bias flag: BA-003 — source concentration, 67% from CaregiverVoices blog**

---

## Emerging Signals

- **THM-006: Cost transparency before treatment** — 3 mentions, patient-call + physician-call + patient-advocacy-blog. Notable persona diversity (patient, physician, advocate) for a 3-mention theme. Too early to score. Watching.
- **THM-007: Medication refill confusion** — 2 mentions, patient-call + NPS. Both from maintenance medication patients with multi-year histories. Too early to score. Watching.

## Bias Audit Summary

| Flag | Theme | Issue | Action |
|------|-------|-------|--------|
| BA-001 | THM-001 | Single-source amplification: 5 of 6 social mentions from 1 viral TikTok (850K views) | Treat source post as 1 data point; require independent structured-channel mentions before roadmap commitment |
| BA-002 | THM-001 | Platform bias: 86% of evidence from unstructured channels (TikTok + Instagram) | Schedule 3-5 patient calls targeting medication onboarding to cross-validate |
| BA-003 | THM-004 | Source concentration: 67% from CaregiverVoices blog | Seek structured-channel signal from care coordinators and physician calls |
| BA-004 | THM-005 | Recency: 100% of mentions from W16-W17, zero prior history | Monitor 2 weeks before committing roadmap resources |

## Input Gap Analysis

**Missing channels this period:**
- **Interview transcripts** — 0 inputs. Interviews provide the richest qualitative signal for understanding root causes. Recommend: schedule 3-5 patient interviews next cycle targeting THM-001 (medication onboarding) and THM-002 (scheduling experience) populations.

**Channel tier imbalance:**
- Unstructured channels represent 48% of inputs (12 of 25) but are heavily concentrated in TikTok (5 inputs, all from 1 viral post) and advocacy blogs (3 inputs from 2 organizations). The unstructured volume is high but the diversity within it is low.
- Semi-structured tier has only 2 inputs (1 NPS, 1 ticket) — 8% of total. This tier is severely under-represented. Recommend: increase NPS collection cadence and review recent support tickets for additional signal.

**Persona gaps:**
- Caregiver persona at 8% (2 inputs). Caregiver experiences with scheduling (THM-002), insurance navigation (THM-003), and medication management (THM-007) would strengthen or challenge current theme framing.
- Sales-prospect persona at 8% (2 inputs). Both provided high-value signal (practice-level operational data). Recommend: request additional sales call notes from pipeline team.

## Week-over-Week Delta

| Metric | Prior Week | 2026-W18 | Delta |
|--------|------------|----------|-------|
| Inputs processed | N/A | 25 | N/A |
| Active themes | N/A | 7 | N/A |
| Avg RICE (top 5) | N/A | 393 | N/A |
| Bias flags | N/A | 4 | N/A |

First digest — no prior period for comparison. WoW deltas will populate starting W19.

Avg RICE (top 5) calculation: (750 + 675 + 338 + 150 + 50) / 5 = 1963 / 5 = 392.6, rounded to 393.

---

*Generated by voc-weekly-digest skill. All scores and recommendations are inputs to product decisions, not substitutes for product judgment.*
