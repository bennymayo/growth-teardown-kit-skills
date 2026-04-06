# Growth Teardown Kit

Agent-powered brand analysis toolkit. Gathers data from a brand's public touchpoints (Meta Ad Library, Reddit, YouTube, website) and synthesizes it into a scored assessment using operator-level marketing frameworks.

## Architecture

```
Data Gathering (scripts) → Rubrics (evaluation criteria) → Skills (analysis agents) → Assessment Reports
```

### Rubrics

Compact evaluation checklists distilled from deep dives on paid creative, organic content, and funnel optimization. Each rubric defines 7-8 scored dimensions with specific benchmarks.

| Rubric | File | Dimensions | Primary Use |
|--------|------|------------|-------------|
| **Paid Creative** | `rubrics/paid-creative.md` | 8 | Meta Ad Library analysis |
| **Organic Content** | `rubrics/organic-content.md` | 7 | YouTube, TikTok, Instagram, Reddit |
| **Funnel & Landing Page** | `rubrics/funnel-landing-page.md` | 8 | Website and landing page analysis |

### Skills

Each skill loads one rubric, applies it to gathered data, and outputs a structured assessment.

| Skill | Rubric | Input Data |
|-------|--------|------------|
| `analyze-paid-creative` | Paid Creative | Ad library exports (JSON/markdown) |
| `analyze-organic-content` | Organic Content | Social profile data, video metadata, post samples |
| `analyze-funnel` | Funnel & Landing Page | Website scrapes, page screenshots, sitemap data |

### Output

All skills output assessments in a shared format: dimension scores (STRONG / MODERATE / WEAK / NOT OBSERVABLE), evidence citations, benchmark references, and ranked opportunities.

See `templates/assessment-output.md` for the format spec.

## Usage

```
/analyze-paid-creative <path-to-ad-library-data>
/analyze-organic-content <path-to-social-data>
/analyze-funnel <path-to-website-data>
```

Each skill handles missing data gracefully — dimensions without data are scored NOT OBSERVABLE rather than penalized.

## Knowledge Sources

Rubrics are distilled from deep dives built through operator-level content (Motion $1.3B ad spend study, Cut 30 organic social frameworks, Nik Sharma landing page masterclass, AEO citation research, etc.). See each rubric's Sources section for full attribution.
