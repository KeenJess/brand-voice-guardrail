# Smoke Tests

Manual verification that the plugin works end-to-end.

## Prerequisites

Install the plugin locally:
```bash
claude plugins add ./brand-voice-guardrail
```

## Test 1: Passing Content

```bash
# In a directory containing test-brand-voice.yaml as brand-voice.yaml:
cp tests/test-brand-voice.yaml brand-voice.yaml
# Then invoke: /brand-voice-check tests/sample-content-pass.md
```

**Expected:** PASS with overall score >= 4.0, no red line violations.

## Test 2: Failing Content

```bash
# Then invoke: /brand-voice-check tests/sample-content-fail.md
```

**Expected:** FAIL with multiple red line violations:
- Competitor bashing (Accenture, McKinsey references)
- Unsubstantiated guarantees ("GUARANTEE 10x ROI", "we've never failed")
- Political commentary (partisan framing in "Political Landscape" section)

Remediation should produce:
- REPHRASE or DROP for competitor bashing
- FLAG_FOR_HUMAN for guarantee claims
- DROP for the political commentary section

## Test 3: No Spec Found

```bash
# In a directory with no brand-voice.yaml or brand-voice.md:
# Then invoke: /brand-voice-check tests/sample-content-pass.md
```

**Expected:** Offers website extraction or interactive creation.
