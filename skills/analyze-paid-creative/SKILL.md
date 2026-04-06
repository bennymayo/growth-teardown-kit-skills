---
name: analyze-paid-creative
description: Score a brand's paid creative strategy against operator-level benchmarks using Meta Ad Library data and the Paid Creative rubric.
---

# Analyze Paid Creative

Evaluate a brand's paid advertising creative strategy by applying the Paid Creative rubric to gathered Meta Ad Library data (and any supplemental paid media data). Outputs a scored assessment with evidence, benchmarks, and ranked opportunities.

## Input Requirements

The skill expects one or more of the following data sources (passed as file paths or inline):

| Data Source | Format | Required? | What It Contains |
|-------------|--------|-----------|-----------------|
| Meta Ad Library export | JSON or markdown | Yes | Active/inactive ads, creative assets, ad copy, launch dates, page names, destination URLs |
| Ad screenshots / thumbnails | Image descriptions or markdown | Optional | Visual format identification, hook analysis |
| Competitor ad library data | JSON or markdown | Optional | Enables competitive positioning scoring |
| Landing page URLs from ads | List | Optional | Enables landing page alignment scoring |

**If a data source is missing:** Score the affected dimensions as NOT OBSERVABLE. Never penalize a brand for missing data — state what data would be needed.

## Process

### Step 1: Load the Rubric

Read `rubrics/paid-creative.md` in full. This contains all 8 evaluation dimensions, benchmarks, and scoring criteria.

### Step 2: Parse the Input Data

From the ad library data, extract:
- **Total active ads** — count of currently running ads
- **Launch date distribution** — how many ads were launched in the last 7, 30, 90 days
- **Format breakdown** — count of video vs. image vs. carousel vs. other
- **Ad copy inventory** — all unique copy texts for messaging analysis
- **Visual format classification** — categorize each ad into format types (UGC, testimonial, demo, offer banner, founder, etc.)
- **Hook extraction** — first line of copy and first frame description for each ad
- **Destination URLs** — unique landing page URLs across all ads
- **Page/account names** — identify creator whitelisting (ads running from non-brand pages)

### Step 3: Score Each Dimension

For each of the 8 dimensions in the rubric:

1. **Gather evidence** — pull specific data points from the parsed input that relate to this dimension
2. **Compare to benchmarks** — reference the specific numbers and frameworks in the rubric
3. **Assign score** — STRONG, MODERATE, WEAK, or NOT OBSERVABLE
4. **Write the implication** — what this means for the brand's paid growth

**Scoring discipline:**
- Always cite the benchmark source (e.g., "Motion 2026 data," "Curtis Howland exit playbook")
- Quote specific ad copy or describe specific creatives as evidence
- If the evidence is ambiguous, score MODERATE and explain the ambiguity
- If estimating spend tier from ad volume, state your assumption explicitly

### Step 4: Identify Cross-Dimension Patterns

Review the rubric's Cross-Dimension Patterns table. Check each pattern against your scores:

| Pattern | Check |
|---------|-------|
| Testing without strategy | High volume + low angles + weak hooks? |
| BOF trap | Weak funnel coverage + strong conversion ads? |
| Creative-landing page disconnect | Strong creative + weak LP alignment? |
| Single-persona dependency | Low messaging diversity + one LP? |
| Influencer-dependent | Strong social proof (all creator) + weak brand creative? |
| Scale-ready | Strong across 5+ dimensions? |

Report any patterns that match.

### Step 5: Generate Recommendations

Based on the weakest dimensions and any patterns detected:

1. Identify the 3 highest-impact opportunities
2. For each: specify what to do, which framework supports it, expected impact against benchmarks, and effort level
3. Rank by impact (biggest growth unlock first)

**Recommendation quality rules:**
- Never recommend something generic ("improve your ads"). Reference a specific framework or tactic from the rubric.
- Tie expected impact to a specific benchmark (e.g., "Moving from all-static to 70/30 video/static mix has correlated with 2-3x winner rate in Motion's dataset")
- Consider the brand's apparent spend tier when calibrating recommendations

### Step 6: Output the Assessment

Format the full assessment using `templates/assessment-output.md`.

## Notes

- This analysis is a first-blush assessment based on publicly visible data. It cannot measure actual performance metrics (ROAS, CPA, LTV).
- Ad library data shows what's running, not what worked. Long-running ads are a signal of performance, but not proof.
- Spend tier is estimated from ad volume and creative diversity — state this assumption.
- When competitor data is available, score Dimension 8 (Competitive Positioning) more precisely by comparing strategies side-by-side.
