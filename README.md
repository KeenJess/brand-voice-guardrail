# Brand Voice Guardrail

A Claude Code plugin that enforces brand voice consistency through closed-loop scoring and adaptive remediation.

## Overview

Most brand voice tools do binary pass/fail scoring. This plugin reasons about *why* content fails, makes targeted per-item decisions (REPHRASE / DROP / REWRITE_SECTION / FLAG_FOR_HUMAN), and escalates intelligently on retry — with a full audit trail.

Two modes: an interactive skill for human-in-the-loop reviews, and a pipeline agent for autonomous content pipelines.

## Quick Start

1. Install the plugin:
   ```bash
   claude plugins add brand-voice-guardrail
   ```

2. Create a `brand-voice.yaml` in your repo root (see `brand-voice.example.yaml` for a template), or let the skill extract one from your website.

3. Check content:
   ```
   /brand-voice-check path/to/content.md
   ```

## Architecture

```
brand-voice-guardrail/
├── skills/brand-voice-check/SKILL.md   # Interactive skill (human-in-the-loop)
├── agents/brand-voice-guardian.md       # Pipeline agent (autonomous + escalation)
└── prompts/
    ├── score.md                         # Parameterized scoring rubric
    ├── remediate.md                     # Decision framework template
    └── extract-voice.md                 # Website → brand voice extraction
```

The skill and agent share three prompt templates. Both follow the same core flow — discover spec, score, remediate — but differ in control:

- **Skill:** single pass, asks user before applying fixes, optional audit log
- **Agent:** up to 3 retries with escalation (REPHRASE → REWRITE_SECTION → DROP), mandatory audit log, JSON return format

## Commands

### `/brand-voice-check [path] [--spec path]`

Interactive brand voice check. Arguments are optional — the skill will ask for content and discover the spec automatically.

**Output:** Visual score bars per dimension, issue list with locations and recommended actions, then an interactive remediation prompt.

## Configuration

Create a `brand-voice.yaml` in your repo root, `docs/`, or `.brand/` directory.

```yaml
name: "Your Brand"

dimensions:
  - name: dimension_name        # snake_case identifier
    description: "What this measures"
    weight: 1.0                 # 0.5-2.0, adjusts importance

red_lines:                      # Any violation auto-fails
  - "Rule in imperative form"

pass_threshold:
  overall: 3.5                  # Weighted average of dimensions
  red_line_compliance: 5        # Must be perfect (== not >=)

voice_constants:
  we_are: ["Trait1", "Trait2"]
  we_are_not: ["Anti1", "Anti2"]

tone_flex:                      # Context for scoring, not hard-scored
  formality: "medium"           # high | medium | low
  energy: "warm"                # high | warm | medium | low
  technical_depth: "medium"     # high | medium | low
```

See `brand-voice.example.yaml` for a fully documented template.

**Spec discovery order:** explicit path argument → `brand-voice.yaml` / `.yml` → `brand-voice.md` / `BRAND_VOICE.md`. If no spec found, the skill offers website extraction or interactive creation.

## Integration

### Dispatching the Pipeline Agent

Other agents can dispatch `brand-voice-guardian` via the Task tool:

```
Task: Check brand voice on blog/post.md using docs/brand-voice.yaml as the spec.
```

The agent returns a JSON summary:

```json
{
  "result": "PASS|FAIL",
  "overall_score": 4.1,
  "retries": 1,
  "audit_log_path": "/absolute/path/to/blog/post.brand-voice-log.json",
  "flagged_for_human": []
}
```

Followed by the completion signal: `DONE: brand-voice-guardrail`

### Audit Log

Every pipeline run writes `<filename>.brand-voice-log.json` next to the content file. The log contains:

- Every scoring pass with full dimension scores and red line violations
- Every remediation decision with `applied: true/false`
- Escalation history (what was tried, why it was escalated)
- `flagged_for_human` items surfaced at top level

## Remediation Actions

| Action | When | Who Acts |
|---|---|---|
| REPHRASE | Language problem, fix is clear | AI auto-fixes |
| DROP | Content fundamentally off-brand | AI removes |
| REWRITE_SECTION | Section needs structural rework | AI rewrites with guidance |
| FLAG_FOR_HUMAN | Ambiguous, sensitive, or AI unsure | Human decides |

### Escalation (Pipeline Mode)

If a fix doesn't resolve the issue:
- REPHRASE (retry 1) → REWRITE_SECTION (retry 2) → DROP or FLAG_FOR_HUMAN (retry 3)
- Escalations never downgrade
- Max 3 retries, then the agent returns failure with full audit log
