---
name: transcript-cleaner
version: 2.0.0
description: >
  Cleans raw transcripts, social posts, and blog content into structured input documents
  ready for theme extraction. Speaker-labels, redacts PII/PHI, and generates required frontmatter.
  Triggers: "clean transcript", "clean call notes", "prepare input", "clean social post",
  "clean tiktok", "clean instagram", "clean blog post", "clean advocacy blog"
---

# Transcript Cleaner

## When to Use

**Mode selection** — the trigger phrase determines the processing mode:

| Trigger | Mode | Description |
|---------|------|-------------|
| `clean transcript` / `clean call notes` | Dialogue | Multi-speaker transcript processing (Steps 1-4 below) |
| `clean social post` / `clean tiktok` / `clean instagram` | Social | Single-speaker social media post processing |
| `clean blog post` / `clean advocacy blog` | Blog | Long-form blog with patient story extraction |

- You have a raw transcript (call recording transcription, chat export, pasted notes) that needs structuring
- You have a social media post (TikTok, Instagram, etc.) with patient or caregiver voice content
- You have a patient advocacy blog post that may contain individual patient stories
- You need to redact PII/PHI before adding a document to `inputs/`
- You have unlabeled dialogue that needs speaker identification
- You're importing data from an external system (Zendesk, Intercom, Salesforce) into the VoC format

## When NOT to Use
- The input already has valid frontmatter and is in the correct format — just drop it in `inputs/`
- You need to summarize or editorialize — this skill preserves raw content, it doesn't interpret it
- You're working with audio files — transcribe externally first, then use this skill on the text output

## Processing Steps

### Step 1: Identify and Label Speakers

If the transcript has speaker labels (e.g., "Agent:", "Customer:", timestamps with names), preserve them.

If unlabeled, infer speakers from context:
- Look for greeting patterns ("Thank you for calling...", "Hi, I'm calling about...")
- Look for role indicators ("Let me check your chart", "My child was diagnosed with...")
- Label as `[PATIENT]`, `[CAREGIVER]`, `[PHYSICIAN]`, `[ADVOCATE]`, `[SALES PROSPECT]` based on role
- If uncertain, label as `[SPEAKER 1]`, `[SPEAKER 2]` and note the ambiguity

### Step 2: Redact PII/PHI

Apply the following redaction patterns. When in doubt, redact.

| Pattern | Replacement | Examples |
|---------|------------|----------|
| Full names (first + last) | `[NAME]` | "John Smith" → "[NAME]" |
| First names in context | `[NAME]` | "Hi John" → "Hi [NAME]" |
| SSN | `[SSN]` | "123-45-6789" → "[SSN]" |
| Date of birth | `[DOB]` | "born 03/15/1985" → "born [DOB]" |
| Phone numbers | `[PHONE]` | "(555) 123-4567" → "[PHONE]" |
| Email addresses | `[EMAIL]` | "john@example.com" → "[EMAIL]" |
| Medical Record Numbers | `[MRN]` | "MRN: 12345678" → "MRN: [MRN]" |
| Street addresses | `[ADDRESS]` | "123 Main St, Apt 4" → "[ADDRESS]" |
| Member/Policy IDs | `[MEMBER_ID]` | "Member ID: ABC123456" → "Member ID: [MEMBER_ID]" |
| Social media handles | `[HANDLE]` | "@username" → "[HANDLE]" (semi-PII; original @mention format preserved in social mode) |
| Provider names | Keep as-is | Provider names are NOT PII in this context |
| Facility names | Keep as-is | Facility names are NOT PII in this context |
| Employer/client names | Keep as-is | Needed for bias auditing |

**Conservative approach:** If a pattern might be PII but you're unsure, redact it. False positives are better than PII leaks.

### Step 3: Generate Frontmatter

Build the YAML frontmatter for the input document. Required fields:

```yaml
---
type: input
channel: [infer from context or ask user]
persona: [infer from speaker role or ask user]
date: [infer from transcript date or ask user]
processed: false
---
```

**Inference rules:**
- `channel`: Allowed values — `patient-call`, `physician-call`, `sales-call`, `nps`, `ticket`, `interview`, `tiktok`, `instagram`, `patient-advocacy-blog`. Infer from context or the trigger phrase used.
- `persona`: Allowed values — `patient`, `caregiver`, `physician`, `advocate`, `sales-prospect`. The *subject* of the feedback, not the recorder. A physician's notes about a patient interaction → persona is `patient` if the feedback is about the patient's experience, `physician` if it's about the physician's workflow pain.
- `client`: Optional. Include if an employer or organization name is mentioned. Omit if not applicable (e.g., social posts, patient advocacy content).
- `date`: Use the transcript/post date, not today's date. If not found, ask the user.

If any required field cannot be inferred, **ask the user** — do not guess.

Optional fields to include if available:
- `severity-hint`: Infer from tone (escalation language = high, routine question = low)
- `source-id`: Include if the raw input has an external ticket/case number
- `segment`: Include if the transcript mentions a specific plan type or population
- `attribution-level`: `anonymous` (no traceability to source), `semi-anonymous` (platform known, handle redacted), or `named` (source consented). Inferred by mode — social defaults to `semi-anonymous`, blog patient stories default to `anonymous`.
- `source-url`: Original URL of the social post or blog. Include if provided by the user.

### Step 4: Assemble Output

Combine frontmatter + speaker-labeled + redacted body into a single markdown file.

**File naming:** `{channel}-{date}-{nnn}.md`
- Use the next available sequence number for that channel+date combination
- Check `inputs/` for existing files to avoid collisions

---

### Mode: Social Post Cleaner

Use this mode for `clean social post`, `clean tiktok`, `clean instagram` triggers.

**Key differences from dialogue mode:**
- **Single-speaker** — no dialogue labeling needed. The entire post is one voice.
- **Platform formatting** — `@mentions` are kept as-is in the body text (they provide context), hashtags are preserved, URLs are cleaned (tracking parameters stripped).
- **Handle redaction** — the post *author's* handle is redacted to `[HANDLE]` in frontmatter and body (semi-PII). Other @mentions in the body are also redacted to `[HANDLE]`.
- **Channel auto-detection** — set `channel` based on the trigger phrase: `clean tiktok` → `tiktok`, `clean instagram` → `instagram`. If the generic `clean social post` trigger is used, ask the user or infer from content.

**Frontmatter for social posts:**

```yaml
---
type: input
channel: tiktok  # or instagram
persona: patient  # infer from content: patient, caregiver, physician, advocate
attribution-level: semi-anonymous
date: 2026-04-20
source-url: [original post URL if provided]
source-post-id: [platform post ID if provided]
engagement:
  views: [if available]
  comments: [if available]
  shares: [if available]
processed: false
---
```

- `source-url` and `source-post-id`: Include if the user provides the post URL or ID. Omit if not available.
- `engagement` fields: Include if the user provides engagement metrics. Omit the entire block if not available.
- `attribution-level`: Always `semi-anonymous` for social posts (platform known, handle redacted).

**File naming:** `{channel}-{date}-{nnn}.md` (e.g., `tiktok-2026-04-20-001.md`)

**Processing steps:** Apply Step 2 (PII/redaction) → Step 3 (frontmatter) → Step 4 (assemble). Skip Step 1 (speaker labels are not applicable).

---

### Mode: Blog Post Cleaner

Use this mode for `clean blog post`, `clean advocacy blog` triggers.

**Key differences from dialogue mode:**
- **Long-form structure** — preserve headings, paragraphs, and narrative flow. Do not flatten into dialogue format.
- **Patient story extraction** — scan the blog post for individual patient stories embedded within the content. A single blog post with N distinct patient stories produces **N+1 files**:
  - **1 parent blog file** containing the full blog text (with patient stories left in place)
  - **N sub-input files**, one per extracted patient story

**Parent blog file:**
- File name: `patient-advocacy-blog-{date}-{nnn}.md` (e.g., `patient-advocacy-blog-2026-04-20-001.md`)
- Persona: `advocate`
- Attribution-level: `semi-anonymous`
- Channel: `patient-advocacy-blog`

**Sub-input files (extracted patient stories):**
- File names: `patient-advocacy-blog-{date}-{nnn}a.md`, `{nnn}b.md`, `{nnn}c.md`, etc.
- Persona: `patient` (or `caregiver` if the story is told from a caregiver's perspective)
- Attribution-level: `anonymous`
- Channel: `patient-advocacy-blog`
- Each sub-input contains only the extracted story text, not the surrounding blog content

**Frontmatter for parent blog:**

```yaml
---
type: input
channel: patient-advocacy-blog
persona: advocate
attribution-level: semi-anonymous
date: 2026-04-20
source-url: [blog URL if provided]
sub-inputs:
  - patient-advocacy-blog-2026-04-20-001a.md
  - patient-advocacy-blog-2026-04-20-001b.md
processed: false
---
```

**Frontmatter for sub-inputs:**

```yaml
---
type: input
channel: patient-advocacy-blog
persona: patient
attribution-level: anonymous
date: 2026-04-20
parent: patient-advocacy-blog-2026-04-20-001.md
processed: false
---
```

**How to detect patient stories:** Look for narrative shifts — named individuals (redact to `[NAME]`), quoted speech, phrases like "one mother told us", "patient X was diagnosed with", age/diagnosis details, or section breaks that introduce a new person's experience. When in doubt, ask the user whether a passage is a distinct patient story.

**Processing steps:** Apply Step 2 (PII/redaction) → identify and extract patient stories → generate frontmatter for parent and each sub-input → assemble all files. Skip Step 1 (no dialogue labeling).

---

## Output Format

```markdown
---
type: input
channel: patient-call
persona: caregiver
date: 2026-04-15
severity-hint: high
processed: false
---

# Caregiver call — medication side effects concern

[CAREGIVER]: Hi, I'm calling because my son has been on the new medication for two weeks and I'm seeing some side effects that worry me.

[PHYSICIAN]: I appreciate you reaching out. Can you describe what you're seeing?

[CAREGIVER]: He's been really lethargic and not eating well. His weight is down since the last visit.

[PHYSICIAN]: Let me pull up his chart. I have him here — [NAME], date of birth [DOB]. I can see the prescription history...
```

## Verification Checklist

Before saving the output:
- [ ] All required frontmatter fields are populated (type, channel, persona, date)
- [ ] `processed` is set to `false`
- [ ] No PII/PHI remains in the body (scan for names, numbers, addresses, handles)
- [ ] Speaker labels are present and consistent throughout (dialogue mode)
- [ ] Original content is preserved — no summarization or editorialization
- [ ] File name follows convention: `{channel}-{date}-{nnn}.md`
- [ ] File is saved to `inputs/` (or `examples/inputs/` if this is test data)

**Social mode additional checks:**
- [ ] `attribution-level` is set to `semi-anonymous`
- [ ] `source-url` is set if the user provided the post URL
- [ ] Engagement fields (views, comments, shares) are included if available
- [ ] Author handle and @mentions are redacted to `[HANDLE]`

**Blog mode additional checks:**
- [ ] Patient stories are extracted as separate sub-input files
- [ ] Sub-input naming follows `{nnn}a`, `{nnn}b` convention
- [ ] Parent file lists all sub-inputs in `sub-inputs` frontmatter field
- [ ] Parent file has `attribution-level: semi-anonymous`, sub-inputs have `attribution-level: anonymous`
- [ ] Each sub-input has a `parent` field pointing to the parent blog file
