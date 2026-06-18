---
type: input
channel:                            # REQUIRED: client-call | discovery | sales-call | win-loss | rfp | survey | ticket | conference-intel | sales-relay | analyst-note
persona:                            # REQUIRED: heor-researcher | rwe-scientist | data-buyer | data-science-champion | medical-affairs | unknown
date:                               # REQUIRED: YYYY-MM-DD — when the interaction occurred
account: ""                         # OPTIONAL: (synthetic/stable) account alias — drives single-account concentration + revenue-weighting. Omit for attribution-limited market signal.
arr-context:                        # OPTIONAL: whale | strategic | mid | small — relative account size for the revenue-weighted view
source-firsthand:                   # OPTIONAL: true | false — first-hand client signal vs. second-hand sales-relay. Set false for sales-relay.
attribution-level:                  # OPTIONAL: named | semi-anonymous | anonymous (attribution-limited)
segment: ""                         # OPTIONAL: therapeutic area / data domain / buyer segment (e.g., "oncology RWE")
severity-hint:                      # OPTIONAL: low | medium | high | critical — submitter's severity estimate
source-id: ""                       # OPTIONAL: external CRM/RFP/case ID (e.g., SF-67890)
source-url: ""                      # OPTIONAL: URL for an analyst note or public conference write-up
processed: false                    # Set to true after Theme Extractor processes this input
---

# [Title — brief description of the interaction]

<!-- Delete this template text after filling in. -->
<!-- File naming convention: {channel}-{date}-{nnn}.md -->
<!-- Example: client-call-2026-05-12-001.md, rfp-2026-05-20-001.md -->

[Raw transcript / feedback text here. Speaker labels for calls; preserve structure for RFPs / surveys / tickets.]

<!-- Notes:
  - Required fields: type, channel, persona, date
  - account: use a synthetic/stable alias — real client names never go in the body (the transcript-cleaner redacts them). Omit for conference-intel / analyst-note.
  - source-firsthand: false for sales-relay or any second-hand ask
  - persona is the underlying CLIENT role; relay/market voice = unknown
  - The theme-extractor reads frontmatter to build the account / arr / source rollups the bias-auditor needs
  - Keep the original text intact — do not summarize or editorialize
  - If this came from the transcript-cleaner skill, PII and client names should already be redacted
-->
