# Kano Model for VoC Classification

Reference guide for applying the Kano model to qualitative Voice-of-Customer data. Adapted from Noriaki Kano's original 1984 framework for use in product contexts where survey-based classification is not available.

## Overview

The Kano model classifies customer needs into categories based on their relationship to satisfaction. The key insight is that **not all needs behave the same way** — some cause dissatisfaction when absent but not satisfaction when present, while others create delight when present but no dissatisfaction when absent. Understanding the category changes how you respond to the need.

## The Five Categories

### Basic (Must-Be)

**Definition:** Expected functionality. Absence causes dissatisfaction; presence is taken for granted. These are table-stakes requirements — users assume they exist and only notice when they are missing.

**Satisfaction curve:** Asymmetric. Fulfillment brings satisfaction up to neutral (zero), but never above. Under-delivery causes sharp dissatisfaction. Over-delivery has no upside.

**Product implication:** Fix basic gaps before investing in performance or delighters. A basic gap is a hole in the boat — no amount of sail improvement matters while you are sinking.

### Performance (One-Dimensional)

**Definition:** More is better, linearly. Satisfaction scales proportionally with how well the need is met. Users can articulate these needs clearly and compare competitors on them.

**Satisfaction curve:** Linear. Better delivery = higher satisfaction. Worse delivery = lower satisfaction. The relationship is proportional and predictable.

**Product implication:** Performance needs are the core of competitive differentiation. Invest where you can measurably outperform alternatives. These are the needs that show up in feature comparison tables.

### Delighter (Attractive)

**Definition:** Unexpected capabilities. Absence is fine — users do not miss what they never expected. Presence creates disproportionate satisfaction and loyalty.

**Satisfaction curve:** Asymmetric (opposite of basic). Non-delivery is neutral. Delivery creates outsized positive response. But the effect decays — today's delighter becomes tomorrow's performance need and next year's basic expectation.

**Product implication:** Delighters build loyalty and reference-ability with clients. They are high-risk, high-reward — if buyers never discover them, the investment is invisible. Pair delighters with enablement so evaluators find them.

### Indifferent

**Definition:** No significant impact on satisfaction either way. Users do not care whether the capability exists. Often reflects engineering-driven features or internal stakeholder requests that do not map to real user needs.

**Product implication:** Deprioritize. If a theme classifies as indifferent, it may indicate that the feedback is coming from a non-representative segment or that the theme was miscategorized. Verify before discarding.

### Reverse

**Definition:** Presence causes dissatisfaction. Rare in product contexts, but occurs when a feature creates complexity or friction for a segment that does not want it (e.g., power users annoyed by onboarding tutorials they cannot skip).

**Product implication:** Make reversible. Offer opt-out or configuration. Reverse needs often surface in personas that are not the primary target — acknowledge the tension rather than ignoring it.

## Why Kano Matters for VoC

Classifying the TYPE of need changes how you respond to it:

| Kano Class | Response Strategy |
|------------|-------------------|
| Basic gap | Fix immediately. Do not roadmap — just fix. No blog post, no launch event. Users expect this to work. |
| Performance | Roadmap and invest. Measure improvement. Communicate progress. This is where competitive positioning lives. |
| Delighter | Prototype and test. Validate that the delight is real before committing. Watch for decay — delighters have a shelf life. |
| Indifferent | Deprioritize. Redirect resources to basic gaps and performance needs. |
| Reverse | Make configurable or removable. Do not force on users who do not want it. |

Without Kano classification, a prioritization framework treats all needs as "things users want, ranked by severity." This leads to chronic underinvestment in basic gaps (they do not score as "exciting") and overinvestment in delighters (they generate enthusiastic quotes that inflate perceived importance).

## Classification Heuristics for Qualitative Data

Traditional Kano analysis uses paired functional/dysfunctional survey questions ("How would you feel if this feature existed?" / "How would you feel if it did not?"). In VoC synthesis, you work with organic qualitative data. Use these heuristics to infer classification from the signal you have.

### Heuristic 1: Emotional Valence

**Anger, frustration, exasperation in quotes** → likely basic gap. The user expected this to work and it did not. The emotional intensity comes from violated expectations, not from desire for improvement.

- "We literally can't run the study without a death date — how is that not in the data?" — anger at missing baseline = basic
- "Your data dictionary is three years out of date, this is unworkable" — frustration at broken expectation = basic

**Measured dissatisfaction, wishing, requesting** → likely performance. The buyer acknowledges the capability exists but wants it to be better.

- "I wish the monthly refresh landed faster — six weeks is a long lag" — scalar improvement = performance
- "It would help if the lab values went back another two years" — enhancement request = performance

**Delight, surprise, unsolicited praise** → likely delighter. The buyer did not expect this and was pleasantly surprised.

- "Wait — you have pre-built cohort templates for this design? That saves us weeks" — unsolicited positive surprise = delighter
- "We didn't even ask for the specialty-pharmacy linkage but it's exactly what we needed" — unexpected value = delighter

**Shrug, indifference, no emotional response** → likely indifferent. The buyer acknowledges the capability but does not care.

- "I guess the portal has a custom theme? Doesn't matter to our evaluation" — indifferent
- "They added some dashboards, whatever — we just pull the flat files" — indifferent

### Heuristic 2: Complaint vs. Request Framing

- **Complaints** ("why can't I...", "it doesn't even...", "this is broken") lean **basic**
- **Requests** ("it would be great if...", "can you add...", "I'd love to see...") lean **performance**
- **Unsolicited praise** ("I was amazed when...", "the best part is...") signals **delighter**

### Heuristic 3: Absence vs. Improvement Language

- **Absence of capability** ("I can't see...", "there's no way to...") = **basic**
- **Existing capability that could be better** ("it's too slow", "the results aren't accurate enough") = **performance**

### Heuristic 4: Benchmark References

- **"Every other app does this"** = basic (industry-wide expectation)
- **"Competitor X does this better"** = performance (competitive comparison on a scale)
- **"No one else does this but it would be great"** = delighter (novel expectation)

### Heuristic 5: Binary vs. Scalar Satisfaction

- **Binary need** (it works or it doesn't, it exists or it doesn't) → lean **basic**
- **Scalar need** (faster, more accurate, more comprehensive) → lean **performance**

## Examples in a B2B Real-World-Data Context

### Basic: Data Provenance & Documentation
**Theme:** "I can see where the data came from and what's in it"
**Evidence:** Buyers express distrust and frustration when they cannot trace data lineage or find a current data dictionary. The expectation is binary — provenance should be documented. Nobody praises a vendor for having a data dictionary; they walk away when it is missing.
**Quotes:** "We can't take this to our regulators without documented provenance — it's a non-starter" (complaint, absence of expected capability).

### Performance: Delivery Latency
**Theme:** "Faster monthly data refresh"
**Evidence:** Clients rate the product relative to refresh lag. Two weeks is better than six; same-month is better still. Satisfaction scales linearly, and they compare to other vendors ("our other source delivers in ten days").
**Quotes:** "The six-week lag means our analyses are always a quarter behind" (scalar comparison, performance framing).

### Delighter: Pre-Built Study Cohort Templates
**Theme:** "Validated cohort templates for common HEOR designs"
**Evidence:** Clients express surprise and delight when the vendor ships ready-to-use, validated cohort definitions they did not expect from a data provider. It shortens time-to-evidence and generates outsized goodwill.
**Quotes:** "You already have a validated oncology cohort template? That just saved my team three weeks" (unsolicited positive surprise).

### Indifferent: Portal Theming
**Theme:** "The data portal supports custom branding"
**Evidence:** When mentioned at all, buyers acknowledge it without sentiment. No buyer has cited portal theming as a reason to license or decline. It does not connect to the core job of building defensible evidence.
**Quotes:** "Sure, there's a branded portal. We just pull the data via the API" (shrug, no engagement).

## Common Pitfalls

### Pitfall 1: Confusing Basic Gaps with Performance Needs

Basic gaps are binary — the capability exists or it does not. Performance needs are scalar — the capability exists but could be better. This distinction matters because the response is different:

- Basic gap: ship the fix, do not iterate on "how good" the fix is
- Performance need: iterate toward measurable improvement

**Test:** Ask "can this need be partially met, and would partial be okay?" If yes, it is performance. If partial fulfillment is still a failure (e.g., "the death-index linkage covers only half our cohort" is not acceptable), it is basic.

### Pitfall 2: Treating All Complaints as Basic

Not every complaint signals a basic gap. "This is too slow" is a complaint, but speed is a performance dimension — it can always be faster. Reserve basic classification for complaints about absent or fundamentally broken capabilities, not suboptimal ones.

### Pitfall 3: Assuming Delighters Stay Delighters

Kano categories are not permanent. Today's delighter becomes tomorrow's performance need (competitors copy it, users get used to it) and next year's basic expectation (everyone has it, absence is noticed). When re-scoring, check whether a previously classified delighter has shifted categories based on new evidence.

### Pitfall 4: Classifying Based on Volume Instead of Signal

A theme raised by many accounts is not automatically basic. Volume tells you about reach, not about the type of need. A delighter can have high volume (many clients are pleasantly surprised) and a basic gap can have low volume (few clients have hit the missing capability yet). Use the emotional and linguistic signals in the quotes, not the mention count.
