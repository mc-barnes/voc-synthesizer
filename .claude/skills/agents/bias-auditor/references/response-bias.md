# Response Bias in B2B Qualitative VoC Research

Reference document for the bias-auditor agent. Covers common biases in qualitative feedback analysis, the B2B-specific bias patterns that matter for a low-N, high-value data product, threshold rationale, and mitigation strategies.

## Overview of Biases in Qualitative Research

### Selection Bias
The accounts who give feedback are not representative of the addressable market. Feedback comes from buyers who chose to engage — and the reasons they engaged (an active deal, a renewal, a complaint) are correlated with what they say. In B2B VoC, selection bias is unavoidable; the goal is to understand its direction and magnitude, not eliminate it.

### Response Bias
Respondents systematically distort in a direction. In B2B this shows up as social desirability (a client softens criticism on a call with their account manager), acquiescence (agreeing with the rep's framing of the ask), and **relay optimism** (a sales rep, incentivized toward the deal, restates "they might buy if…" as firm demand).

### Recency / Deal-Cycle Bias
Recent events are over-weighted — both by buyers (they remember this quarter's blocker) and by analysts (the newest deal feels most relevant). In B2B the dominant form is **deal-cycle clustering**: an active deal generates a burst of asks that look like durable strategy but are really the deal clock talking.

### Availability Heuristic
Vivid, high-stakes feedback is more memorable than mundane-but-frequent feedback. One dramatic lost deal ("we lost the $2M account because of X") can anchor a roadmap more than a steady trickle of quiet asks for Y — even when Y has broader support.

### Survivorship Bias *(now a first-class check — Win/Loss Asymmetry)*
VoC data captures accounts still in the room — active clients and live prospects. Churned accounts and lost deals are absent, yet they hold the most decision-relevant signal: *why* buyers said no. A theme with no lost-deal perspective has an unmeasured blind spot.

### Confirmation / Strategic Bias *(now a first-class check)*
Analysts and product teams notice and weight signal that confirms a bet already made. If the org has committed to an EHR-data push, ambiguous client feedback gets read as "they want more EHR depth." The theme looks well-evidenced because the team went looking for it. The auditor tests themes against the declared `strategic-bets`.

---

## B2B VoC-Specific Biases

### Single-Account Concentration
One account — often a whale — generates most of a theme's mentions. Its idiosyncratic data need gets read as market-wide demand. A single buyer's ask, however large the buyer, is not a market until a second independent account raises it.

**Why it matters:** A roadmap that optimizes for the loudest account compounds — that account gets more attention, raises more asks, and further dominates the signal, while quieter (and possibly broader) needs go unaddressed.

**How it distorts prioritization:** Mention-count ranking pushes the concentrated theme up the stack. The fix is to count **distinct accounts**, require cross-account corroboration, and (for revenue context) weight by `arr-context` in the scorer — not to dismiss the theme, which may be a genuine bespoke opportunity.

### Sales-Relay / Optimism Bias
Signal that arrives second-hand through the sales team (`sales-relay`, `source-firsthand: false`) is systematically optimistic. "They'd close if we had X" is filtered through a rep who wants the deal and reframed in the language of demand.

**Why it matters:** Relayed asks overstate willingness to buy and under-state the conditions attached. They are leads to verify, not validated demand.

**How it distorts prioritization:** Treating relayed optimism as first-hand demand inflates a theme's apparent strength. Discount it against first-hand client signal and seek direct confirmation on a discovery or client call.

### Chatty-Account Volume (the B2B vocal minority)
Mention volume per account is a function of relationship depth and engagement cadence, not need breadth. A highly engaged account in an active deal files more asks than a strategic account that talks to you twice a year — regardless of whose need is more representative.

**Why it matters:** Ten mentions from one account is one data point with a loud voice. Counting mentions instead of accounts mistakes engagement for breadth.

**How it distorts prioritization:** Score reach on distinct accounts and the addressable segment, never raw mention count.

### Win/Loss Survivorship
The accounts you hear from are the ones still engaged. Lost deals and churned clients — who often left *because* of the exact gap a theme describes — are absent unless you deliberately source win/loss interviews.

**Why it matters:** Without lost-deal signal, you systematically under-weight the asks that actually cost revenue. A theme corroborated by a churned account is stronger evidence, not weaker.

### Deal-Cycle Temporal Clustering
A single live deal can spike a theme's mentions in one period, making an active negotiation look like a durable market shift.

**Why it matters:** Spikes tied to one deal are real (that deal needs something) but not strategic signal. The right response is often deal-specific (a bespoke deliverable), not a portfolio bet.

**How it distorts prioritization:** A deal-cycle spike inflates `weekly_counts` and `total_mentions`. Separate the active-deal ask from the durable, multi-cycle pattern; read trend over a trailing window and quarter-to-date, not week-over-week.

### Attribution-Limited Market Signal
Conference intel and analyst notes carry no named account. They are valuable for sizing the *segment*, but they are not distinct accounts and must not be counted as either broad corroboration or as a concentrated single-account theme.

**Why it matters:** Letting unattributable chatter masquerade as buyer signal both over-states breadth (it sounds like "the market wants this") and can trip account-count math as if it were a real low-N theme. Flag it as attribution-limited and use it only to inform the segment estimate.

---

## Threshold Rationale

The bias-auditor uses seven checks with default thresholds. Each is a heuristic, not a statistical test — sensitive enough to catch meaningful bias, specific enough to avoid flooding a low-N report. **Low-N discipline governs all of them: see below.**

### Low-N Suppression (the meta-rule)
B2B themes routinely rest on 2–4 mentions from 1–2 accounts. At that size, "single-account concentration" and "recency" are *expected artifacts of small N*, not independent biases. Do not stack Checks 1, 2, and 3 as three flags on one thin theme — raise the account-count flag once and fold concentration/recency in as context. Escalate concentration or recency as standalone flags only when the theme has **≥3 distinct accounts**. Null/attribution-limited sources are never counted as distinct accounts.

### 50% — Single-Account Concentration (≥3 accounts)
No single account should be more than half of a theme's signal once the theme is large enough for "skewed" to differ from "small." Below 50% there is enough cross-account signal to support generalizability; above 50% the theme is "a thing [account] raised," not "a thing the market needs." Gated on ≥3 distinct accounts so it doesn't fire on every 2-account theme.

### 50% — Recency / Single-Deal-Cycle (≥3 accounts)
A theme that is >50% from the most recent period or one deal lacks longitudinal/multi-deal evidence. Lower than the consumer 80% because B2B periods are sparse — a "recent quarter" carries more weight when each period holds few mentions. Gated on ≥3 accounts.

### 3 — Minimum Distinct Accounts
Below 3 distinct accounts, distribution analysis is noise: at 2 accounts, one account is 50% of the theme by construction. This is the floor at which concentration and persona analysis begin to carry weak signal. Count **distinct named accounts**, not mentions.

### Champion-vs-Buyer — Persona Imbalance
Assessed functionally across client roles: champion (`data-science-champion`, `rwe-scientist`) vs. economic buyer (`data-buyer`) vs. researcher/end-user (`heor-researcher`, `medical-affairs`). The flag that matters is **economic-buyer-absent**: a theme loved by technical champions but never raised by a buyer won't convert to revenue. `unknown` (relay/market voice) is excluded from the balance.

### 50% — Sales-Relay Share
When more than half of a theme's mentions are second-hand (`sales-relay` / `source-firsthand:false`), the theme rests on relay optimism. Below 50% there is enough first-hand signal to anchor it; above 50% it needs direct client confirmation before it influences the roadmap.

### Zero — Win/Loss Presence
Binary: if no `win-loss`/churned-account input backs a theme (`win_loss_present: false`), flag the survivorship gap. This is not "the theme is wrong" — it's "the most decision-relevant perspective (why deals were lost) is missing."

### Strategic-Bet Alignment — Confirmation
For each theme, check alignment with the declared `strategic-bets` and assess evidence independence. If `strategic-bets` is empty/absent, run advisory-only (surface themes that appear to confirm a prevailing narrative, recommend a human sanity-check, assert no specific bet).

---

## Mitigation Strategies by Bias Type

### Single-Account Concentration — Mitigation
1. **Require cross-account corroboration before roadmap commitment.** Strategic bets need ≥2 independent accounts; major data investments need ≥3.
2. **Count accounts, not mentions.** Present both a mention view and a distinct-account view so a chatty account can't masquerade as breadth.
3. **Check if the concentration is a genuine bespoke opportunity.** Sometimes one account's need is real and unique — tag it as account-specific (candidate for a custom deliverable), don't dismiss it.
4. **Ask the scorer for the revenue-weighted view.** A single whale account's ask may be small by client count but large by dollars — that's the RICE$ lens, reported separately.

### Sales-Relay / Optimism — Mitigation
1. **Discount relayed signal against first-hand.** Weight `source-firsthand:false` mentions below direct client signal in any breadth/strength assessment.
2. **Seek direct confirmation.** Convert a relayed ask into a discovery or client call before treating it as validated demand.
3. **Track conversion.** Note whether relayed "they'd buy if…" asks ever convert to first-hand asks or closed deals; persistent non-conversion is a tell.

### Recency / Deal-Cycle — Mitigation
1. **Separate the active-deal ask from the durable pattern.** Tag deal-cycle spikes; require signal across 2+ deal cycles or quarters for a portfolio bet.
2. **Read trend over a trailing window + quarter-to-date,** not week-over-week — WoW% on small counts is noise.
3. **Respond to the deal operationally** (a bespoke deliverable, a deal-specific commitment) while the durable pattern accrues evidence.

### Account-Count / Low-N — Mitigation
1. **Do not stack distribution checks on thin themes.** Raise account-count once; treat the theme as a candidate signal.
2. **Tag as "candidate" and set a review trigger** at ≥3 distinct accounts.
3. **Keep it in the report.** Low account count means low confidence in distribution, not low importance — surface it with the caveat.

### Persona Imbalance — Mitigation
1. **Seek the missing role.** A champion-only theme needs economic-buyer confirmation; a buyer-only theme needs a technical champion to validate feasibility/fit.
2. **Tag champion-only themes** so prioritization accounts for the conversion risk.
3. **Don't count `unknown`** toward the role balance — it is sourcing, not a role.

### Win/Loss Survivorship — Mitigation
1. **Source win/loss and churn interviews** for any theme heading toward a roadmap commitment.
2. **Treat lost-deal corroboration as a confidence boost** in the scorer (+5%), not a penalty.
3. **Flag the blind spot explicitly** in the report when win/loss signal is absent.

### Confirmation / Strategic — Mitigation
1. **Independent review.** Have someone not invested in the bet review the evidence base for selection effects.
2. **Check evidence independence.** Did the theme surface across independent accounts and channels, or only where the team went looking?
3. **Name the bet.** When `strategic-bets` is populated, state which bet the theme aligns with so the reader can weigh the risk of motivated reasoning.

### Attribution-Limited Market Signal — Mitigation
1. **Route it to the segment estimate, not the account count.** Use conference/analyst signal to size the addressable segment; never count it as a distinct account.
2. **Label it.** Report what share of a theme's signal is attribution-limited so decision-makers can weigh it.
