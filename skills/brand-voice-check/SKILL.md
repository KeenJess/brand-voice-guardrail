---
name: brand-voice-guardrail:brand-voice-check
description: Check content against a brand voice specification — scores multi-dimensional compliance, identifies violations with locations, and offers adaptive remediation (REPHRASE/DROP/REWRITE_SECTION/FLAG_FOR_HUMAN). Use when reviewing marketing copy, blog posts, emails, docs, or any branded content.
---

# Brand Voice Check

**Announce at start:** "Running brand voice check."

## Flow

Follow these steps in order. Do not skip steps.

### Step 1: Discover Brand Voice Spec

Search for the brand voice specification in this priority order. Stop at the first match:

1. **Explicit path** — if the user provided a spec path as an argument, use it
2. **Structured YAML** — search for `brand-voice.yaml` or `brand-voice.yml` in: repo root, `docs/`, `.brand/`
3. **Prose markdown** — search for `brand-voice.md`, `BRAND_VOICE.md`, or `docs/brand-voice.md`

If found (YAML or markdown), read it and proceed to Step 2.

If NOT found, offer two options:

> "No brand voice spec found. I can help create one:
>
> **A) Extract from website** — give me your URL and I'll analyze your site to draft a brand-voice.md
> **B) Build interactively** — I'll ask a few questions about your audience, tone, and red lines
>
> Which approach?"

**If website extraction (A):**
- Ask for the website URL (or 3-5 representative URLs)
- Use WebFetch to retrieve homepage + about page + 2-3 blog posts (or user-provided URLs)
- Read `prompts/extract-voice.md` from this plugin's directory
- Fill `{{PAGES}}` with the concatenated fetched page content
- Present the generated spec to the user for review
- Save as `brand-voice.yaml` in the repo root after approval

**If interactive creation (B):**
- Ask: "Who is your target audience?" (one question)
- Ask: "Describe your brand's personality in 3-5 words" (one question)
- Ask: "What content should your brand NEVER produce? List 3-5 red lines." (one question)
- Generate a `brand-voice.yaml` from their answers using sensible defaults for dimensions and thresholds
- Present for review and save after approval

### Step 2: Normalize the Spec

If the spec is YAML, parse it directly into: dimensions, red_lines, pass_threshold, voice_constants, tone_flex.

If the spec is prose markdown, interpret it to extract:
- Scoring dimensions (3-5) with descriptions and weights
- Red lines
- Thresholds (default: overall 3.5, red_line_compliance 5)
- Voice constants (we are / we are not)
- Tone flex settings

Present the interpreted dimensions to the user: "I've extracted these scoring dimensions from your brand voice doc: [list]. Look right?"

Wait for confirmation before proceeding.

### Step 3: Identify Content to Check

If the user provided a content file path as an argument, use it.

Otherwise ask: "Which file should I check?"

Read the content file.

### Step 4: Score

Read `prompts/score.md` from this plugin's directory. Fill in the placeholders with the normalized spec and content:

- `{{BRAND_NAME}}` — from spec name field or filename
- `{{DIMENSIONS}}` — formatted list of dimensions with descriptions and weights
- `{{RED_LINES}}` — numbered list of red line rules
- `{{WE_ARE}}` — comma-separated voice constants
- `{{WE_ARE_NOT}}` — comma-separated anti-traits
- `{{TONE_FLEX}}` — formality, energy, technical depth settings
- `{{CONTENT}}` — the full text of the content file
- `{{OVERALL_THRESHOLD}}` — from pass_threshold.overall
- `{{RED_LINE_THRESHOLD}}` — from pass_threshold.red_line_compliance

The scoring prompt instructs you to return JSON. Parse the JSON response.

### Step 5: Display Results

Show the score report in this visual format:

```
Brand Voice Check — <filename>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ PASS (4.2/5.0) — or — ✗ FAIL (3.2/5.0, red line violated)

  dimension_name_1  ████████░░ 4/5
  dimension_name_2  ██████░░░░ 3/5
  red_line_compliance ██████████ 5/5 — or — ██████░░░░ 3/5 ← N violations

Issues:
  ✗ Location — violation description → ACTION
  ⚠ Location — issue description → ACTION
```

Use `████` (filled) and `░░` (empty) blocks to create visual bars. Scale: 2 characters per point (10 chars total for 5/5).

Mark red line violations with `✗`. Mark other issues with `⚠`.

### Step 6: Handle Result

**If PASS:** Congratulate the user. Ask if they'd like to save an audit log. Done.

**If FAIL:** Proceed to Step 7.

### Step 7: Remediate

Read `prompts/remediate.md` from this plugin's directory. Fill in:

- `{{BRAND_VOICE_SPEC}}` — the raw text content of the spec file exactly as read (do not reformat or summarize)
- `{{CONTENT}}` — the content text
- `{{SCORE_REPORT}}` — the JSON score report from Step 4
- `{{PREVIOUS_DECISIONS}}` — "None (first pass)" for initial run

Parse the remediation plan JSON.

Present the decisions in a readable format:

```
Remediation Plan:
  REPHRASE         Paragraph 5 — "Unlike [Competitor]..." → Remove competitor reference, reframe as outcome
  FLAG_FOR_HUMAN   Section 3 — "We guarantee 10x ROI" → Human review needed (potential legal claim)
  REWRITE_SECTION  Section 2 — Restructure to lead with business impact, not technical details
  DROP             Section 4 — Fundamentally off-brand, no salvage
```

Then ask:

> "Apply the REPHRASE, DROP, and REWRITE_SECTION fixes? (FLAG_FOR_HUMAN items need your input) [y/n]"

**If yes:**
- For each REPHRASE decision: use the Edit tool to apply the specific instruction at the identified location
- For each DROP decision: use the Edit tool to remove the content at the identified location
- For each REWRITE_SECTION decision: use the Edit tool to rewrite the section following the instruction
- Skip FLAG_FOR_HUMAN items — list them at the end for manual attention
- After all fixes applied, re-run Step 4 (score) and Step 5 (display) once
- Show before/after scores

**If no:** Show the remediation plan as guidance for the user to fix manually.

### Step 8: Audit Log (Optional)

Ask: "Save audit log? [y/n]"

If yes, write a JSON file next to the content file as `<content-filename>.brand-voice-log.json`:

```json
{
  "timestamp": "<ISO 8601>",
  "content_file": "<relative path to content file>",
  "brand_voice_spec": "<relative path to spec file>",
  "mode": "interactive",
  "passes": [
    {
      "pass_number": 1,
      "score_report": { ... },
      "decisions": [
        { "location": "...", "action": "REPHRASE", "reason": "...", "applied": true }
      ],
      "escalations": []
    }
  ],
  "final_result": "pass|fail",
  "flagged_for_human": [
    { "location": "...", "reason": "..." }
  ]
}
```
