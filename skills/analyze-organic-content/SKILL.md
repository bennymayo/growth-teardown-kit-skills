---
name: analyze-organic-content
description: Score a brand's organic social and content strategy against 2026 frameworks using social profile data, video samples, and posting history.
---

# Analyze Organic Content

Evaluate a brand's organic social media and content strategy by applying the Organic Content rubric to gathered social data. Outputs a scored assessment with evidence, benchmarks, and ranked opportunities.

## Input Requirements

The skill expects one or more of the following data sources (passed as file paths or inline):

| Data Source | Format | Required? | What It Contains |
|-------------|--------|-----------|-----------------|
| Social profile data | JSON or markdown | Yes | Platform presence, follower counts, account type, bio/links |
| Post samples | Markdown or JSON | Yes | Recent posts with captions, engagement metrics (likes, comments, shares, views), posting dates |
| Video content analysis | Markdown | Optional | Transcript excerpts, visual descriptions, format classification |
| YouTube channel data | JSON or markdown | Optional | Video titles, view counts, upload frequency, subscriber count |
| Reddit presence data | JSON or markdown | Optional | Subreddit activity, brand mentions, community engagement |
| Competitor organic data | JSON or markdown | Optional | Enables comparative content strategy analysis |

**If a data source is missing:** Score the affected dimensions as NOT OBSERVABLE. Never penalize a brand for missing data — state what data would be needed.

## Process

### Step 1: Load the Rubric

Read `rubrics/organic-content.md` in full. This contains all 7 evaluation dimensions, benchmarks, and scoring criteria.

### Step 2: Parse the Input Data

From the social data, extract:
- **Platform inventory** — which platforms they're active on, account types (creator vs. brand)
- **Posting frequency** — posts per week, consistency over time, gaps
- **Content classification** — categorize each post/video into the 4 content types (storytelling, rankings/ratings, breakdowns, scenarios) or "other" (product promo, announcement, lifestyle)
- **Virality strategy identification** — which of the 6 strategies is most represented (humor, episodic, art-directed, expert, spectacle, influencer)
- **Engagement metrics** — likes, comments, shares, views per post. Comment-to-view ratio as engagement signal.
- **Hook/opening analysis** — first line of caption, first frame of videos
- **Bio and link analysis** — what's in the bio, where does the link go
- **Set/environment notes** — from video thumbnails or descriptions, what does the filming environment look like

### Step 3: Score Each Dimension

For each of the 7 dimensions in the rubric:

1. **Gather evidence** — pull specific data points from the parsed input
2. **Compare to benchmarks** — reference the specific numbers and frameworks in the rubric
3. **Assign score** — STRONG, MODERATE, WEAK, or NOT OBSERVABLE
4. **Write the implication** — what this means for the brand's organic growth

**Scoring discipline:**
- Always cite the benchmark source (e.g., "Cut 30 framework," "Kallaway 6-layer system")
- Quote specific post captions or describe specific videos as evidence
- If evaluating video quality from metadata only (no transcript), note the limitation
- For YouTube: evaluate both short-form and long-form separately if both exist

### Step 4: Identify Cross-Dimension Patterns

Review the rubric's Cross-Dimension Patterns table. Check each pattern:

| Pattern | Check |
|---------|-------|
| Product catalog masquerading as social | No strategy + all promotion + weak storytelling? |
| Content without conversion | Strong content + weak engagement/funnel? |
| Quantity without quality | High cadence + weak storytelling + weak hooks? |
| Platform mismatch | Good content on wrong platform + brand accounts? |
| Expert content engine | Strong expert content + strong cadence + strong engagement? |
| Ready for paid amplification | Strong across 4+ dimensions + consistent traction? |

Report any patterns that match.

### Step 5: Generate Recommendations

Based on the weakest dimensions and any patterns detected:

1. Identify the 3 highest-impact opportunities
2. For each: specify what to do, which framework supports it, expected impact, and effort level
3. Rank by impact (biggest growth unlock first)

**Recommendation quality rules:**
- Reference specific content types or strategies from the rubric (e.g., "Start with rankings/ratings format — the 2026 cheat code per Cut 30 data")
- Consider whether the brand has an available expert or would need to hire one
- For YouTube recommendations, distinguish between long-form (compounding authority) and short-form (cross-posting)
- For Reddit, note whether organic community presence exists or if they're invisible

### Step 6: Output the Assessment

Format the full assessment using `templates/assessment-output.md`.

## Notes

- Organic content assessment is qualitative by nature — engagement numbers vary enormously by niche and account size. Score relative to the brand's own trajectory and category, not absolute numbers.
- View counts on TikTok/Instagram are volatile. Focus on consistency and trend direction rather than individual post performance.
- Reddit presence may be community-driven (mentions by users) or brand-driven (official posts). Both matter but differently — community mentions signal organic demand, brand posts signal engagement strategy.
- "Expert content is the 2026 cheat code" — but the window is ~9 months. Weight recommendations toward this format unless the brand has a clear reason to pursue a different strategy.
