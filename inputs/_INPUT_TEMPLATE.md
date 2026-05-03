---
type: input
channel:                            # REQUIRED: patient-call | physician-call | sales-call | nps | ticket | interview | tiktok | instagram | patient-advocacy-blog
persona:                            # REQUIRED: patient | caregiver | physician | advocate | sales-prospect
date:                               # REQUIRED: YYYY-MM-DD — when the interaction occurred
client: ""                          # OPTIONAL: Organization name (for B2B contexts or bias auditing)
attribution-level:                  # OPTIONAL: identified | semi-anonymous | anonymous
source-url: ""                      # OPTIONAL: URL of the social post, blog, or original source
source-post-id: ""                  # OPTIONAL: Platform-specific post ID (for tracking amplification)
engagement-views:                   # OPTIONAL: View count on source post (social/unstructured channels)
engagement-comments:                # OPTIONAL: Comment count on source post
engagement-shares:                  # OPTIONAL: Share/repost count on source post
segment: ""                         # OPTIONAL: Population segment, condition, or region
severity-hint:                      # OPTIONAL: low | medium | high | critical — submitter's severity estimate
source-id: ""                       # OPTIONAL: External system ID (e.g., ZEN-12345, SF-67890)
processed: false                    # Set to true after Theme Extractor processes this input
---

# [Title — brief description of the interaction]

<!-- Delete this template text after filling in. -->
<!-- File naming convention: {channel}-{date}-{nnn}.md -->
<!-- Example: patient-call-2026-04-15-001.md, tiktok-2026-04-20-001.md -->

[Raw transcript / feedback text here. Can include speaker labels, timestamps, etc.]

<!-- Notes:
  - Required fields: type, channel, persona, date
  - Client is optional — omit for anonymous social media inputs
  - For social media inputs: set attribution-level, source-url, and engagement fields
  - For blog posts: set attribution-level and source-url
  - The theme-extractor agent reads frontmatter to build segment distributions
  - Keep the original text intact — do not summarize or editorialize
  - If this came from the transcript-cleaner skill, PII should already be redacted
-->
