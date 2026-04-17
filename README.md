# Brand Voice Guardrail

A Claude Code plugin that enforces brand voice consistency through closed-loop scoring and adaptive remediation.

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

## Two Modes

### Interactive (Skill)

Invoke `/brand-voice-check` to score content with visual results, then approve or reject suggested fixes.

### Pipeline (Agent)

Dispatch the `brand-voice-guardian` agent from your content pipeline for autonomous scoring with escalation:

```
Task: Check brand voice on blog/post.md using brand-voice.yaml as the spec.
```

The agent retries up to 3 times with intelligent escalation (REPHRASE → REWRITE_SECTION → DROP) and writes a mandatory audit log.

## Brand Voice Spec

The plugin discovers your spec automatically. Supported formats:

| Format | File | Notes |
|---|---|---|
| Structured YAML | `brand-voice.yaml` | Explicit dimensions, red lines, thresholds |
| Prose markdown | `brand-voice.md` | Free-form doc — Claude interprets dimensions at runtime |
| Website extraction | (generated) | Skill analyzes your website and drafts a spec |

Search paths: repo root → `docs/` → `.brand/`

## Remediation Actions

| Action | When | Who Acts |
|---|---|---|
| REPHRASE | Language problem, fix is clear | AI auto-fixes |
| DROP | Content fundamentally off-brand | AI removes |
| REWRITE_SECTION | Section needs structural rework | AI rewrites with guidance |
| FLAG_FOR_HUMAN | Ambiguous, sensitive, or AI unsure | Human decides |

## Audit Log

Every pipeline run writes `<filename>.brand-voice-log.json` with the full decision chain — scores, decisions, escalations, and flagged items.
