---
name: analyze-funnel
description: Score a brand's website, landing pages, and conversion funnel against operator-level CRO, AEO, and funnel architecture benchmarks.
---

# Analyze Funnel & Landing Page

Evaluate a brand's website and landing page strategy by applying the Funnel & Landing Page rubric to gathered site data. Outputs a scored assessment with evidence, benchmarks, and ranked opportunities.

## Input Requirements

The skill expects one or more of the following data sources (passed as file paths or inline):

| Data Source | Format | Required? | What It Contains |
|-------------|--------|-----------|-----------------|
| Website scrape | Markdown or HTML | Yes | Homepage content, key page content, navigation structure, footer links |
| Landing page scrapes | Markdown or HTML | Yes | Dedicated landing pages, PDPs, pricing pages |
| Sitemap / page inventory | JSON, XML, or list | Optional | Full inventory of pages on the site |
| Ad destination URLs | List | Optional | Landing page URLs from Meta Ad Library (connects to Rubric A) |
| Competitor website data | Markdown or HTML | Optional | Enables competitive positioning comparison |
| Screenshot descriptions | Markdown | Optional | Visual layout, CTA placement, hero section design |

**If a data source is missing:** Score the affected dimensions as NOT OBSERVABLE. Never penalize a brand for missing data — state what data would be needed.

## Process

### Step 1: Load the Rubric

Read `rubrics/funnel-landing-page.md` in full. This contains all 8 evaluation dimensions, benchmarks, and scoring criteria.

### Step 2: Parse the Input Data

From the website/landing page data, extract:

**Page-level analysis:**
- **Page type classification** — homepage, PDP, landing page, listicle, advertorial, pricing, blog, comparison, FAQ, quiz/assessment
- **Hero section** — what's above the fold? (angle-first or feature-first? Problem or product?)
- **Section inventory** — map the page top-to-bottom: what sections exist? (hero, social proof, features, how it works, pricing, FAQ, testimonials, CTA)
- **CTA inventory** — every CTA on the page with copy text and position
- **Social proof inventory** — all proof elements (logos, testimonials, reviews, certifications, case studies) with specificity and verifiability assessment

**Site-level analysis:**
- **Page count and diversity** — how many distinct page types exist?
- **Navigation structure** — what's in the nav and footer? How many pages linked from footer?
- **Comparison pages** — any "X vs Y" or "Alternative to" pages?
- **FAQ presence** — structured Q&A on product pages?
- **LLM infrastructure** — check for .txt files (robots.txt, humans.txt, security.txt), structured data, prompt presets
- **Content visibility** — is critical content behind hover states, scroll-to-load, dropdowns, or video-only?

**Funnel-level analysis:**
- **Ad-to-page alignment** — if ad URLs are available, check whether distinct ads land on distinct pages
- **Email/SMS capture** — pop-ups, embedded forms, lead magnets, exit intent
- **Post-purchase signals** — founder email mentions, onboarding references, cross-sell visible

### Step 3: Score Each Dimension

For each of the 8 dimensions in the rubric:

1. **Gather evidence** — pull specific data points from the parsed input (quote CTA text, describe hero content, count proof elements)
2. **Compare to benchmarks** — reference the specific numbers and frameworks in the rubric
3. **Assign score** — STRONG, MODERATE, WEAK, or NOT OBSERVABLE
4. **Write the implication** — what this means for the brand's conversion and growth

**Scoring discipline:**
- Always cite the benchmark source (e.g., "Nik Sharma 5-question loop," "MKT1/Casey Hill DoWhatWorks data," "AEO Strategy Playbook")
- Quote specific page copy, CTA text, or section content as evidence
- For LLM readability: actually check whether key content is in plain text vs. hidden in interactive elements
- If the site has both a main site and dedicated landing pages, score both — the landing pages may compensate for a weak main site

### Step 4: Identify Cross-Dimension Patterns

Review the rubric's Cross-Dimension Patterns table. Check each pattern:

| Pattern | Check |
|---------|-------|
| Beautiful but invisible | Strong angle + strong proof + weak LLM readability? |
| Generic funnel | Weak page diversity + weak angle + weak positioning? |
| Trust gap | Weak social proof + weak objection handling? |
| Conversion leak | Strong creative (from Rubric A if available) + weak conversion mechanics? |
| Future-proof | Strong LLM readability + strong comparison pages + strong proof? |
| Mature funnel | Strong across 5+ dimensions? |

Report any patterns that match. If a Rubric A (Paid Creative) assessment exists for the same brand, cross-reference for the "Conversion leak" pattern.

### Step 5: Generate Recommendations

Based on the weakest dimensions and any patterns detected:

1. Identify the 3 highest-impact opportunities
2. For each: specify what to do, which framework supports it, expected impact against benchmarks, and effort level
3. Rank by impact (biggest conversion unlock first)

**Recommendation quality rules:**
- Reference specific frameworks (e.g., "Build a quiz/assessment flow — converts at 20-40% vs. 2-4% standard per Landing Page CRO data")
- Distinguish quick wins (add FAQ module, fix footer linking) from structural changes (build new page types)
- For LLM readability fixes: prioritize comparison pages and FAQ modules — these have triple duty (search + humans + LLM citations)
- Consider the brand's maturity — a startup with one PDP gets different advice than an established brand with 50+ pages

### Step 6: Output the Assessment

Format the full assessment using `templates/assessment-output.md`.

## Cross-Rubric Integration

This skill can incorporate findings from other rubrics when available:

- **From Rubric A (Paid Creative):** Check for creative-to-landing-page disconnect. Are distinct ad angles landing on distinct pages?
- **From Rubric B (Organic Content):** Check whether organic content (expert videos, educational posts) is repurposed on the website. Is there a content hub or blog?

When cross-rubric data is available, include a "Cross-Rubric Signals" section in the assessment output, after Cross-Dimension Patterns.

## Notes

- This analysis evaluates publicly visible site elements. It cannot measure actual conversion rates, bounce rates, or session behavior.
- "LLM Readability" is increasingly important — Webflow gets included in 60% of AI search answers with only 2% market share because their site is structured for LLM parsing. LLM-referred traffic converts at 6x the rate of organic.
- Some dimensions (especially Funnel Coherence) benefit from having the full data gathering layer's output — ad data, social data, and site data together. If only site data is available, note limitations in the Data Gaps section.
- Mobile experience matters but is hard to assess from scrapes. Note if the site appears to be mobile-responsive and flag if there are desktop-only elements.
