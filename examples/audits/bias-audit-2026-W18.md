---
type: bias-audit
period: 2026-W18
generated: 2026-05-02
themes-audited: 7
inputs-analyzed: 25
---

## Bias Audit Report

**Run date:** 2026-05-02
**Themes audited:** 7 (active only)
**Inputs analyzed:** 25
**Verdict:** BIAS FLAGS RAISED

---

### Findings

- **BA-001 [SINGLE-SOURCE AMPLIFICATION]** THM-001: "Medication side effect anxiety"
  **Finding:** 5 of 6 social media mentions (83%) trace to comments on a single viral TikTok post (source-post-id: tiktok-viral-sideeffects-001, 850K views, 4,200 comments, 12,000 shares). The 5 TikTok inputs are reactions to one stimulus — they share the framing, emotional context, and algorithmic amplification of the original post.
  **Risk:** The 5 comments are not 5 independent patient experiences. They are 5 reactions to 1 viral moment. Treating them as independent mentions inflates the theme's apparent breadth and urgency. The viral post's engagement (850K views) is >10x the platform median estimate (50K for health-related TikTok), confirming algorithmic amplification rather than organic patient reporting. Building a product response based on a single viral moment wastes resources if the issue is narrower than it appears.
  **Recommendation:** Treat the source post as 1 data point regardless of comment volume. The theme currently has 2 structurally independent data points: 1 patient call (W14) and 1 viral TikTok cluster (W17). Require 3+ independent structured-channel mentions (patient calls, physician calls) before committing roadmap resources. Schedule targeted patient outreach on medication onboarding experience to generate independent signal.

- **BA-002 [PLATFORM BIAS]** THM-001: "Medication side effect anxiety"
  **Finding:** 86% of THM-001 evidence (6 of 7 mentions) from unstructured channels (5 TikTok, 1 Instagram). Only 14% from structured channels (1 patient call).
  **Risk:** TikTok and Instagram audiences skew younger (18-44), more digitally active, and more likely to share emotional or dramatic content. Older patients, patients with limited digital literacy, and patients who experience side effects but do not use social media are invisible in this data. The theme may over-represent the concerns of younger, digitally fluent patients while under-representing the experience of elderly patients (like the 74-year-old described in tiktok-2026-04-22-002, who could not self-report and was described by a caregiver).
  **Recommendation:** Cross-validate with structured channels before roadmap commitment. Specifically: review recent patient call transcripts for medication side effect mentions that may have been coded under other themes, and ask care coordinators whether medication counseling gaps are surfacing in patient conversations. If structured channels corroborate, confidence increases from 50% toward 70%.

- **BA-003 [SOURCE CONCENTRATION]** THM-004: "Caregiver burnout / support gap"
  **Finding:** 67% of THM-004 mentions (2 of 3) originate from a single source: the CaregiverVoices advocacy blog (caregivervoices.org). The remaining mention is an Instagram post from a caregiver. No structured-channel signal (zero patient calls, zero physician calls mentioning caregiver burden).
  **Risk:** CaregiverVoices is a mission-driven advocacy organization. Their content is curated to maximize impact for caregiver support — the framing is inherently pre-synthesized and may not reflect the priorities of the platform's actual caregiver user base. The blog's survey data (N=340) provides useful context but represents one organization's sample with unknown methodology details. Without structured-channel corroboration, the theme reflects advocacy-world framing rather than direct product feedback.
  **Recommendation:** Seek structured-channel signal before elevating this theme. Ask care coordinators: "Are caregivers raising burnout or support concerns in patient calls?" Review physician-call notes for mentions of caregiver stress affecting patient care adherence. If structured channels corroborate, reclassify as product-relevant. If the theme remains blog-only, maintain as an advocacy signal and explore whether caregiver support partnerships (not product features) are the appropriate response.

- **BA-004 [RECENCY]** THM-005: "Telehealth quality concerns"
  **Finding:** 100% of THM-005 mentions (3/3) from W16-W17 (Apr 19-22). The theme has zero prior-week signal — it did not exist before the current analysis window.
  **Risk:** The signal may be a transient spike driven by a platform event (software update, infrastructure issue, configuration change) rather than a durable experience problem. A single week of signal at N=3 is insufficient to justify roadmap commitment. The apparent urgency may decay within 1-2 weeks if the underlying cause is event-driven.
  **Recommendation:** Monitor for 2 additional weeks (through W20) before committing roadmap resources. If signal persists at 1+ mentions per week in W19-W20, reclassify as durable and re-score with higher confidence. If it decays to zero, investigate whether a specific platform event caused the Apr 19-22 cluster. Check telehealth platform reliability logs for the period to determine if there was a measurable uptick in connection failures.

### Systemic Patterns

- **Social media volume distortion.** THM-001 has 7 mentions, making it the second-highest by volume — but 5 of those are TikTok comments on a single viral post. If we count the viral cluster as 1 independent data point (per single-source amplification methodology), THM-001 has 3 independent signals (1 patient call, 1 viral cluster, 1 Instagram post). This recount puts it on par with THM-003 (5 independent mentions) and THM-002 (6 independent mentions) in signal breadth, not ahead. Product teams should prioritize by independent signal count, not raw mention count, when social amplification is present.

- **Unstructured channel volume.** 48% of all inputs (12 of 25) come from unstructured channels (TikTok, Instagram, patient-advocacy-blog). Within the unstructured set, 5 inputs trace to 1 TikTok post and 3 inputs trace to 2 advocacy organizations. The apparent diversity of the unstructured sample is lower than the channel count suggests. True independent sources in the unstructured tier: ~5 (1 TikTok post cluster, 3 Instagram posts from 3 users, 2 advocacy organizations with 3 posts). Effective sample size for theme extraction is closer to 18 independent signals than 25 total inputs.

### What Looks Sound

- **THM-002: "Appointment scheduling friction"** — Balanced across 3 channel tiers (structured: patient-call, sales-call; semi-structured: ticket; unstructured: instagram), 2 personas (patient, sales-prospect), and 4 ISO weeks (W14-W17). No concentration, recency, channel skew, or amplification flags. 6 mentions with steady distribution — no spikes or decay. This is the highest-confidence theme in the registry. The signal is independently corroborated by two sales prospects (Lakeview Medical Group, Midwest Family Health Partners) experiencing the same scheduling failures from the provider-operations side.

- **THM-003: "Insurance pre-authorization delays"** — Mentions from 4 personas (physician, patient, caregiver, advocate), 3 channels (physician-call, instagram, patient-advocacy-blog), and 2 channel tiers. The physician-call signal provides clinical data (turnaround time metrics, case studies) that anchors the patient and caregiver narratives. No flags raised. Confidence is moderate — would benefit from additional structured-channel signal (patient calls describing pre-auth delays directly).

### Sample Composition

| Dimension | Segment | Count | % of Total |
|-----------|---------|-------|-----------|
| Channel Tier | Structured | 11 | 44% |
| Channel Tier | Semi-structured | 2 | 8% |
| Channel Tier | Unstructured | 12 | 48% |
| Persona | Patient | 15 | 60% |
| Persona | Physician | 3 | 12% |
| Persona | Advocate | 3 | 12% |
| Persona | Caregiver | 2 | 8% |
| Persona | Sales-prospect | 2 | 8% |
| Channel | Patient-call | 6 | 24% |
| Channel | TikTok | 5 | 20% |
| Channel | Instagram | 4 | 16% |
| Channel | Patient-advocacy-blog | 3 | 12% |
| Channel | Physician-call | 3 | 12% |
| Channel | Sales-call | 2 | 8% |
| Channel | NPS | 1 | 4% |
| Channel | Ticket | 1 | 4% |
| Channel | Interview | 0 | 0% |
| Week | W14 | 3 | 12% |
| Week | W15 | 5 | 20% |
| Week | W16 | 7 | 28% |
| Week | W17 | 10 | 40% |

---

*Generated by bias-auditor agent. All flags are advisory — they inform confidence levels, not veto decisions. See references/response-bias.md for methodology.*
