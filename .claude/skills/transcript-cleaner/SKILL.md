---
name: transcript-cleaner
version: 2.0.0
description: >
  Cleans raw call transcripts and feedback documents (RFPs, surveys, tickets, win/loss
  notes, conference/analyst intel) into structured input documents ready for theme
  extraction. Speaker-labels, redacts PII/PHI and real client identifiers, and generates
  required frontmatter.
  Triggers: "clean transcript", "clean call notes", "prepare input", "clean rfp",
  "clean win-loss", "clean discovery notes", "clean conference notes"
---

# Transcript Cleaner

## When to Use

**Mode selection** — the input shape determines the processing mode:

| Trigger | Mode | Description |
|---------|------|-------------|
| `clean transcript` / `clean call notes` / `clean discovery notes` / `clean win-loss` | Dialogue | Multi-speaker call processing (client / discovery / sales / win-loss). Steps 1–4 |
| `clean rfp` / `clean survey` / `clean ticket` / `clean conference notes` / `clean analyst note` | Document | Single-source structured text (no dialogue labeling) |

- You have a raw call transcript (client call, discovery, sales/demo, win/loss interview) that needs structuring
- You have an RFP / feasibility request, survey verbatim, support ticket, or conference/analyst note to capture
- You need to redact PII/PHI and real client identifiers before adding a document to `inputs/`
- You're importing data from an external system (Salesforce, Gong, a CRM, an RFP portal) into the VoC format

## When NOT to Use
- The input already has valid frontmatter and is in the correct format — just drop it in `inputs/`
- You need to summarize or editorialize — this skill preserves raw content, it doesn't interpret it
- You're working with audio files — transcribe externally first, then use this skill on the text output

## Processing Steps

### Step 1: Identify and Label Speakers (Dialogue mode)

If the transcript has speaker labels, preserve them. If unlabeled, infer from context:
- Look for greeting / framing patterns ("Thanks for taking the call…", "We're evaluating data sources for…")
- Look for role indicators ("our HEOR team needs…", "from a procurement standpoint…", "as the data science lead…")
- Label by side and role: `[CLIENT — DATA BUYER]`, `[CLIENT — RWE SCIENTIST]`, `[CLIENT — HEOR]`, `[VENDOR — ACCOUNT MGR]`, `[VENDOR — SC]` (solutions consultant)
- If uncertain, label `[SPEAKER 1]`, `[SPEAKER 2]` and note the ambiguity

### Step 2: Redact PII/PHI and Client Identifiers

Apply the following. When in doubt, redact.

| Pattern | Replacement | Notes |
|---------|------------|-------|
| Full / first names of individuals | `[NAME]` | Redact the people on the call |
| Email / phone / address | `[EMAIL]` / `[PHONE]` / `[ADDRESS]` | Contact info |
| **Client / account name (free text)** | `[ACCOUNT]` | Real client names do not appear in the body. The account is captured separately in the `account` frontmatter field (see below) |
| Exact deal / ARR figures | bucket to `arr-context` | "$2.4M ARR" → recorded as `arr-context: whale`, not a raw figure |
| Any patient-level identifiers / PHI | `[PHI]` | RWD discussions may reference sample records — never retain real patient identifiers |
| Internal employee names | `[NAME]` | |
| Product / data-asset names | Keep as-is | Needed to identify themes |

**Account handling (important):** the bias-auditor needs to know *which account* said what (single-account concentration). So the cleaner does **not** discard the account — it records it in the `account` frontmatter field as a **stable identifier**. For a private production repo this may be the client name; for anything shared, example, or test data, use a **synthetic, stable alias** (e.g., `Northwind Bio`) so the same account maps to the same alias across inputs. The raw client name never appears in the body text.

**Conservative approach:** if a token might be PII or a client identifier, redact it from the body. The structured `account` / `arr-context` fields carry the signal the auditor needs.

### Step 3: Generate Frontmatter

```yaml
---
type: input
channel: [infer from context or ask user]
persona: [infer from speaker role or ask user]
date: [infer from transcript date or ask user]
account: [synthetic/stable account alias, if applicable]
arr-context: [whale | strategic | mid | small, if known]
source-firsthand: [true | false]
processed: false
---
```

**Inference rules:**
- `channel`: Allowed — `client-call`, `discovery`, `sales-call`, `win-loss`, `rfp`, `survey`, `ticket`, `conference-intel`, `sales-relay`, `analyst-note`. Infer from context or the trigger phrase.
- `persona`: Allowed — `heor-researcher`, `rwe-scientist`, `data-buyer`, `data-science-champion`, `medical-affairs`, `unknown`. The *client role whose need this is* — not who recorded it. A sales-relayed ask takes the underlying client role if known, else `unknown`. Conference/analyst market voice is `unknown`.
- `account`: The (synthetic/stable) account alias. Omit only for genuinely unattributable market signal (`conference-intel`, `analyst-note`).
- `arr-context`: `whale | strategic | mid | small` — relative account size. Drives the revenue-weighted view. Omit if unknown.
- `source-firsthand`: `true` for direct client signal; `false` for `sales-relay` / second-hand. Always set `false` for the `sales-relay` channel.
- `date`: Use the transcript/document date, not today's date. If not found, ask.

If any required field (`type`, `channel`, `persona`, `date`) cannot be inferred, **ask the user** — do not guess.

Optional fields to include if available:
- `severity-hint`: Infer from stakes language (dealbreaker/blocker = high; nice-to-have = low)
- `source-id`: External CRM/RFP/case number
- `segment`: Therapeutic area, data domain, or buyer segment (e.g., "oncology RWE")
- `attribution-level`: `named` (client identified, consented), `semi-anonymous` (account known, individuals redacted), `anonymous` / attribution-limited (conference/analyst with no account)
- `source-url`: Original URL for an analyst note or public conference write-up, if provided

### Step 4: Assemble Output

Combine frontmatter + (speaker-labeled, Dialogue mode) + redacted body into a single markdown file.

**File naming:** `{channel}-{date}-{nnn}.md` — use the next available sequence number for that channel+date; check `inputs/` for collisions.

---

### Mode: Document Cleaner

Use for `clean rfp`, `clean survey`, `clean ticket`, `clean conference notes`, `clean analyst note`.

**Key differences from Dialogue mode:**
- **Single-source / structured** — no dialogue labeling. Preserve the document's structure (an RFP's numbered asks, a survey's verbatim, a ticket's description).
- **Attribution varies by channel** — `rfp` / `survey` / `ticket` are account-attributed (`semi-anonymous`); `conference-intel` / `analyst-note` are typically attribution-limited (no `account`; persona `unknown`).
- **For `sales-relay`** — set `source-firsthand: false`, persona = the underlying client role if known else `unknown`, and capture the relaying context without inflating it as first-hand.

**Processing steps:** Apply Step 2 (redaction) → Step 3 (frontmatter) → Step 4 (assemble). Skip Step 1 (no speakers).

---

## Output Format

```markdown
---
type: input
channel: discovery
persona: rwe-scientist
date: 2026-05-12
account: Northwind Bio
arr-context: whale
source-firsthand: true
severity-hint: high
processed: false
---

# Discovery call — oncology survival analysis data needs

[CLIENT — RWE SCIENTIST]: We're scoping a real-world overall-survival study, and the blocker is mortality. We need a reliable death date linked at the patient level.

[VENDOR — SC]: Understood. Today we surface mortality through claims signals; a dedicated death-index linkage is on the roadmap. What coverage would you need?

[CLIENT — RWE SCIENTIST]: For this to work we'd need death-index linkage across the full cohort — partial coverage doesn't pass methods review. Honestly [ACCOUNT] can't license without it.
```

## Verification Checklist

Before saving the output:
- [ ] All required frontmatter fields are populated (`type`, `channel`, `persona`, `date`)
- [ ] `processed` is set to `false`
- [ ] No PII/PHI remains in the body (names, contact info, patient identifiers)
- [ ] No real client name appears in the body — it is captured (synthetic/stable alias) in the `account` field
- [ ] `source-firsthand` is set (and is `false` for `sales-relay`)
- [ ] `arr-context` is set when account size is known
- [ ] Speaker labels are present and consistent (Dialogue mode)
- [ ] Original content is preserved — no summarization or editorialization
- [ ] File name follows convention: `{channel}-{date}-{nnn}.md`
- [ ] File is saved to `inputs/` (or `examples/inputs/` if this is test data — synthetic only)

**Document mode additional checks:**
- [ ] Document structure preserved (numbered RFP asks, survey verbatim, ticket description)
- [ ] `conference-intel` / `analyst-note` have persona `unknown` and no `account` (attribution-limited)
- [ ] `attribution-level` reflects the channel (account-attributed vs. attribution-limited)
