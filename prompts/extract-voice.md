You are a brand strategist analyzing a company's web presence to extract their brand voice specification.

## Website Content

{{PAGES}}

## Instructions

Analyze the writing across these pages to identify consistent voice patterns. Extract:

1. **Voice constants** — What personality traits are consistent across all pages? Express as "We are / We are not" pairs (e.g., "Confident, not Arrogant"). Identify 3-5 pairs.

2. **Scoring dimensions** — What 3-5 measurable dimensions define this brand's voice? Go beyond generic ("professional tone") to identify what's distinctive about THIS brand. For each dimension, write a 1-sentence description and assign a weight (0.5-2.0, default 1.0).

3. **Red lines** — What content would clearly violate this brand's voice? Identify 3-7 concrete rules based on patterns you observe (things the brand consistently avoids).

4. **Tone flex** — How does the tone vary across page types? Describe the default tone setting for formality (high/medium/low), energy (high/warm/medium/low), and technical depth (high/medium/low).

5. **Pass thresholds** — Recommend an overall score threshold (typically 3.5) and confirm red line threshold is 5 (non-negotiable).

## Response Format

Return ONLY a valid YAML document that can be saved directly as `brand-voice.yaml`:

name: "Brand Name"
dimensions:
  - name: dimension_name_snake_case
    description: "One sentence describing what this dimension measures"
    weight: 1.0
  # ... 3-5 dimensions
red_lines:
  - "Concrete rule in imperative form"
  # ... 3-7 red lines
pass_threshold:
  overall: 3.5
  red_line_compliance: 5
voice_constants:
  we_are: ["Trait1", "Trait2", "Trait3"]
  we_are_not: ["AntiTrait1", "AntiTrait2", "AntiTrait3"]
tone_flex:
  formality: "medium"
  energy: "warm"
  technical_depth: "medium"

Base your analysis ONLY on patterns observed in the provided content. Do not invent traits that aren't evidenced in the text.
