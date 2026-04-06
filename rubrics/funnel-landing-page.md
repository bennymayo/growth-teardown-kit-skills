# Rubric: Funnel & Landing Page

## Sources

- Nick Sharma Landing Page Masterclass (Nik Sharma, Limited Supply) — Angle-first architecture, 5-question loop, push/pull section balance, social proof tiers, shop section playbook
- Landing Page CRO knowledge base — Page type matching (listicle/product/advertorial), transformation proof, "How We're Different" section, assessment conversion (10x vs. standard pages)
- MKT1 Newsletter (Emily Kramer + Casey Hill / DoWhatWorks, 30+ examples) — Website as LLM training data, verifiable social proof, LLM-style onramps, migration simplification
- AEO Strategy Playbook — .txt files, prompt presets, footer mega-linking, FAQ modules, competitive comparison pages, things LLMs can't read, citation behavior
- LLM Search Optimization — Webflow case study (60% AI answers with 2% market share, 6x conversion from LLM traffic)
- Growth Frameworks (Curtis Howland) — CVR benchmarks, add-to-cart rates, checkout completion, avatar-based landing pages

---

## Scoring Scale

| Score | Meaning |
|-------|---------|
| **STRONG** | Executing at or above benchmark. Clear strategic intent. |
| **MODERATE** | Some evidence of the dimension, but gaps or inconsistency. |
| **WEAK** | Minimal or absent. Significant opportunity. |
| **NOT OBSERVABLE** | Insufficient data to evaluate. |

---

## Dimension 1: Page Type Diversity

**What to look for:** Do distinct page types exist for different traffic temperatures and funnel stages? Or does everything land on one page?

**Framework (Landing Page CRO):**

| Page Type | Traffic Temp | Role |
|-----------|-------------|------|
| Listicle | Cold (TOF) | Soft sell, education, comparison |
| Advertorial | Warm (MOF) | Story-driven, editorial feel |
| Product page / PDP | Hot (BOF) | Direct conversion, specs, reviews |
| Quiz / Assessment | Any | Personalization, 10x conversion vs. standard pages |
| Lead magnet page | Cold-Warm | Email/SMS capture via value exchange |

**Benchmarks:**
- Using all three core types (listicle + PDP + advertorial) moved one brand from 0.9% → 5% CVR
- Grüns: 6 avatar-based landing pages for one product → $500M valuation in 20 months
- Assessment/quiz pages convert at 20-40% vs. standard 2-4%

**Scoring:**
- STRONG: 3+ distinct page types visible. Dedicated landing pages per audience/angle. Quiz or assessment flow exists.
- MODERATE: Homepage + PDP. Maybe one dedicated landing page. No listicle or advertorial.
- WEAK: Everything goes to the homepage or a single PDP. No page diversity at all.

---

## Dimension 2: Angle Architecture

**What to look for:** Does the primary landing page lead with a clear problem + customer + angle? Or is it feature-first with no narrative?

**Framework (Nik Sharma 5-Question Loop):**
Every section of a landing page should answer one of these:
1. **What** is this product/service?
2. **Why** should I care? (the problem it solves)
3. **What's the benefit** to me specifically?
4. **Why is this the best option** vs. alternatives?
5. **When/how** do I get started?

**Push/Pull balance:**
- Push sections: Drive toward conversion (benefits, proof, CTA)
- Pull sections: Give the reader a break (education, lifestyle, story)
- Target: 70-80% push / 20-30% pull

**Scoring:**
- STRONG: Clear problem-first or angle-first hero. All 5 questions answered on the page. Push-heavy with strategic pull sections. Distinct narrative arc from top to bottom.
- MODERATE: Feature-first hero but some angle appears below the fold. 3-4 of the 5 questions answered. Some push/pull balance.
- WEAK: Feature-dump or spec-list page. No angle. No narrative. Hero is just the product name + "shop now." The 5 questions are not addressed.

---

## Dimension 3: Social Proof Quality

**What to look for:** Type, specificity, and verifiability of social proof on the page.

**Benchmarks:**
- Static logo bars score 18/100 on DoWhatWorks' A/B predictor for SaaS (MKT1/Casey Hill)
- Basic stats ("trusted by 10,000+ teams") perform similarly poorly
- Three tiers of social proof (Nik Sharma): Reviews/ratings, Established sources (press, awards, certifications), Authentic UGC

**What works (MKT1 examples):**
- Hover-to-reveal quotes with real name/role/photo on each logo (Clay)
- Metrics + playbooks behind logos, not just quotes (HeyReach)
- Filterable customer pages by industry with case study links (Linear, Intercom)
- Linked testimonials that point to original source on Twitter/LinkedIn/G2 (CentralHQ)
- Security certifications prominently displayed — SOC 2, GDPR, ISO (Clay, Sierra)
- Migration-segmented social proof — "Migrated off [Competitor]" (Pylon)

**Scoring:**
- STRONG: Multiple proof types (reviews + press + UGC). Specific, verifiable claims. Real names and photos. Linked to original sources. Enterprise: security certs visible.
- MODERATE: Reviews present but generic. One type of proof only. Testimonials without names or photos. "Trusted by X" without verification.
- WEAK: No social proof on the page. Or a single vague quote. Or unverifiable claims ("loved by millions").

---

## Dimension 4: Conversion Mechanics

**What to look for:** CTA clarity and hierarchy. Conversion flow design. Friction reducers. Pricing visibility.

**Benchmarks:**
- CVR: 3%+ average, top 10% hit 4.7%+ (Curtis Howland exit playbook)
- Add-to-cart: 7-10%
- Checkout completion: 60%+
- Assessment/quiz: 20-40% conversion (10x standard)
- Price-per-use framing outperforms raw price (Nik Sharma)
- Strikethrough CTA text + two-step variant selector boost conversion (Nik Sharma)

**CTA hierarchy checklist:**
- Primary CTA above the fold?
- Secondary CTAs at strategic points below fold?
- CTA copy is specific (not just "Learn More")?
- Pricing page exists and is accessible? (MKT1: non-negotiable in 2026)
- Meeting scheduling directly from the site? (Default, RevenueHero, ChiliPiper)
- LLM-style input box as product onramp? (Lovable, Framer, Mutiny)

**Scoring:**
- STRONG: Clear CTA hierarchy. Multiple conversion paths (direct buy, quiz, lead magnet). Pricing visible. Friction reducers present (money-back, free trial, easy start). Meeting scheduling for services.
- MODERATE: CTA exists but buried or generic ("Learn More"). One conversion path. Pricing hidden. Some friction reducers.
- WEAK: No clear CTA. Or CTA is confusing/competing. No pricing. High friction (long forms, gated information). "Contact us" as only option.

---

## Dimension 5: LLM Readability

**What to look for:** Is the site structured so AI models can parse, understand, and cite the content? This determines whether the brand appears in AI-generated answers.

**Framework (AEO Strategy Playbook + MKT1):**

| Element | What to Check | Why It Matters |
|---------|--------------|---------------|
| FAQ modules | Structured Q&A on product pages | Easiest format for LLMs to parse and cite |
| .txt files | humans.txt, lawyers.txt, security.txt in footer | Clean structured endpoints for agents |
| Footer mega-linking | 20+ critical pages linked from footer | LLMs overweight globally-navigable content |
| Competitive comparison pages | "X vs Y" pages | Triple duty: search + humans + LLM "X vs Y" answers |
| Prompt presets | "Ask ChatGPT / Claude / Perplexity" links | Confidence signal — let the LLM do the selling |
| Changelog | Visible on site | Signals active development, keeps site fresh for crawlers |

**Things LLMs CANNOT read (invisible content):**
- Hover states and tooltips
- Scroll-to-load content
- Video without transcripts
- Content in dropdown menus

**Scoring:**
- STRONG: FAQ modules on key pages. Comparison pages exist. Footer links to 20+ pages. No critical content hidden in hover/scroll/dropdown. Structured data or .txt files present.
- MODERATE: Some FAQ content. Basic footer. No comparison pages. Some content hidden in dropdowns or scroll-to-load.
- WEAK: No FAQ. Minimal footer. Critical information hidden behind interactions LLMs can't perform. No structured data. Site is effectively invisible to AI models.

---

## Dimension 6: Competitive Positioning on Page

**What to look for:** Does the site explicitly address why this brand/product is different from alternatives? Are there comparison pages?

**Benchmarks:**
- "How We're Different" section: high-converting when it addresses the objection directly (Landing Page CRO)
- Framer's Claude comparison page ranked in ChatGPT within 1 month of going live (MKT1)
- Railway: "Alternative to [competitor logos]" after each feature section — subtle but effective
- The strongest positioning names a problem nobody else talks about (Paid Social Creative Strategy)

**Scoring:**
- STRONG: Explicit "How We're Different" or comparison section. Dedicated comparison pages for top competitors. Category-defining language. Differentiation is specific and verifiable.
- MODERATE: Some differentiation implied but not explicit. No comparison pages. Product positioning exists but doesn't directly address alternatives.
- WEAK: No competitive positioning. Site could belong to any brand in the category. No differentiation claims. Silent on alternatives.

---

## Dimension 7: Objection Handling

**What to look for:** Are common buyer objections addressed on the page? Through what mechanism?

**Framework (Nik Sharma — objections as conversion levers):**
- FAQ section addressing real objections (not marketing puffery)
- Visual proof / infographics for trust-dependent claims
- Money-back guarantees, risk reversals
- Security certifications, compliance badges
- "Will this actually work for me?" answered visually (before/after in hero for transformation products)

**Benchmarks:**
- Transformation proof above the fold — "The transformation proof IS the hero section" (Landing Page CRO)
- Infographic systems outperform text copy for trust-dependent products on cold traffic
- For e-commerce: "Does this work?" + "Is it safe?" + "Can I return it?" must be answered on every PDP

**Scoring:**
- STRONG: 5+ objections addressed on the page (FAQ, visual proof, guarantees). Transformation proof above fold if applicable. Security/compliance visible for enterprise.
- MODERATE: Some objections addressed but incomplete. FAQ exists but is thin. Guarantee buried in footer.
- WEAK: No objection handling. Common concerns unaddressed. FAQ missing. No risk reversal or guarantees visible.

---

## Dimension 8: Funnel Coherence

**What to look for:** Does the full journey from ad/search → landing page → conversion → post-purchase hold together as a coherent experience?

**Framework (Cut 30 full funnel context + Growth Frameworks):**
- Every piece of content should be usable at multiple funnel stages (landing page, pre-call, email, post-purchase)
- Ad angle should match landing page angle (creative-LP disconnect is the most common leak)
- Lead capture should flow into email/SMS nurture
- Post-purchase experience matters (founder email, onboarding, cross-sell)

**What to check:**
- Do ad angles match landing page angles? (Or does every ad land on the same generic page?)
- Is there an email/SMS capture mechanism?
- Is there evidence of post-purchase content (founder emails, onboarding sequence)?
- For services: do pre-call assets exist (case studies, explainers sent before a meeting)?
- Is content repurposed across the funnel, or does each stage feel disconnected?

**Scoring:**
- STRONG: Clear ad → page → conversion flow with angle matching. Email/SMS capture visible. Post-purchase signals (onboarding, founder email). Content repurposed across stages.
- MODERATE: Some funnel coherence but gaps. Email capture exists but no nurture evidence. Ads and pages partially aligned.
- WEAK: No funnel coherence. All traffic to one page. No email capture. No post-purchase experience visible. Each touchpoint feels like a different brand.

---

## Cross-Dimension Patterns

| Pattern | Dimensions | Signal |
|---------|-----------|--------|
| **Beautiful but invisible** | Strong angle + strong proof + weak LLM readability | Great site for humans but AI models can't parse it. Losing ground in AI search. |
| **Generic funnel** | Weak page diversity + weak angle + weak positioning | One-size-fits-all approach. Conversion is capped. Highest leverage: build dedicated pages. |
| **Trust gap** | Weak social proof + weak objection handling | Visitors don't believe the claims. Can't convert skeptical traffic. Need proof infrastructure. |
| **Conversion leak** | Strong creative (from Rubric A) + weak conversion mechanics | Good traffic arriving at bad pages. Fix the page before spending more on ads. |
| **Future-proof** | Strong LLM readability + strong comparison pages + strong proof | Built for both humans and AI. Will compound as AI search grows. |
| **Mature funnel** | Strong across 5+ dimensions | Funnel is working. Next move: incrementality testing, channel expansion, or CRO optimization. |
