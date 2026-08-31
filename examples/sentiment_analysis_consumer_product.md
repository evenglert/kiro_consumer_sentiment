# Multi-Source Consumer Sentiment Scoring (MSCSS)
## General Instructions for Web-Based Sentiment Analysis of Any Consumer Product

**Purpose:** Translate real consumer opinions scraped from the web into a sentiment score from 0 (very bad) to 10 (superb)  
**Applicable to:** Any consumer product in any category (skincare, food, electronics, household, pharma, etc.)

---

## How to Use This Document

1. Read the 7-step methodology below
2. Copy the **Analysis Template** at the bottom into a new file named `sentiment_[BRAND]_[PRODUCT].md`
3. Fill in all `[PLACEHOLDERS]` with product-specific information
4. Execute each step and record findings in your results file
5. Produce the final composite score and summary

---

## Step 1 — Product Understanding

Before searching for reviews, build a factual baseline about the product from the brand's own sources.

**Questions to answer:**
- What is the exact product name, brand, and product line?
- What category does it belong to? (skincare, food supplement, electronics, cleaning product, etc.)
- What problem does it solve / what does it promise?
- What are the key ingredients, technologies, or features?
- What efficacy or performance claims does the brand make?
- Are there caveats in those claims? (small print, cherry-picked stats, sponsored studies, sample size)
- When was it launched and in which markets?
- What is the price range?

**Where to look:**
- Official brand website (product page, press releases, FAQ)
- Brand's own social media channels
- Manufacturer/distributor press releases
- Regulatory databases if relevant (e.g., EU cosmetics, FDA, CE marking)

**Output:** A concise product fact sheet. Record it in Step 1 of your results file.

---

## Step 2 — Source Identification

Before scraping, map out all platforms where the product may be sold or discussed. Prioritize by trust level — sources with verified purchases and no brand editorial control carry more weight.

### Universal Source Tiers

| Tier | Trust Level | Platform Type | Examples |
|---|---|---|---|
| 1 | ★★★★★ | Community forums & Q&A | Reddit, Quora, specialized forums (e.g., Babycentre, MakeupAlley, Head-Fi, AVForums) |
| 2 | ★★★★☆ | Verified retail reviews | Amazon, major national e-commerce platforms (see category-specific list below) |
| 3 | ★★★☆☆ | Specialist retail | Category-specific retailers with review systems (e.g., Sephora, MediaMarkt, iHerb) |
| 4 | ★★★☆☆ | General review aggregators | Trustpilot, Google Reviews, Yelp, Testberichte.de, Erfahrungen.com |
| 5 | ★★☆☆☆ | Social & video | YouTube, TikTok, Instagram, Facebook groups |
| 6 | ★☆☆☆☆ | Brand-owned content | Brand website testimonials, curated case studies, sponsored influencer posts |

> Tier 6 content should always be collected for completeness but assigned minimal scoring weight — it is editorially controlled by the brand.

### Category-Specific Platforms to Prioritize

Adapt Tier 2 and Tier 3 based on the product category:

| Product Category | Key Retail & Review Platforms |
|---|---|
| Skincare / Beauty | Amazon (.de, .com, .co.uk, .fr), Douglas, Notino, Flaconi, ShopApotheke, Sephora, LookFantastic, Cult Beauty, Beautypedia, INCI Beauty |
| Food & Supplements | Amazon, iHerb, Vitacost, Myprotein, dm, Rossmann, Rewe, Edeka online |
| Electronics / Tech | Amazon, MediaMarkt, Saturn, Best Buy, Newegg, RTINGS.com, GSMArena, Head-Fi |
| Household / Cleaning | Amazon, Walmart, Target, Tchibo, Otto |
| Pharma / OTC | ShopApotheke/Redcare, DocMorris, Boots, Walgreens, PatientsLikeMe |
| Baby / Family | Amazon, Babymarkt, Babylist, What to Expect forums |
| Pet | Amazon, Zooplus, Chewy, Zooroyal |
| Automotive | Amazon, Conrad, AutoDoc, forums (e.g., VW Vortex, BimmerFest) |

### Reddit Communities to Search by Category

| Product Category | Relevant Subreddits |
|---|---|
| Skincare | r/SkincareAddiction, r/EuropeanSkincare, r/acne, r/Rosacea, r/30PlusSkinCare, r/Eczema |
| Food & Nutrition | r/nutrition, r/EatCheapAndHealthy, r/supplements |
| Electronics | r/gadgets, r/BuyItForLife, r/audiophile, r/HomeImprovement |
| Baby | r/BabyBumps, r/NewParents, r/beyondthebump |
| Pet | r/dogs, r/cats, r/AskVet |
| General consumer | r/BuyItForLife, r/ProductReviews, r/frugal |

---

## Step 3 — Parallel Web Scraping

Run searches simultaneously across all relevant tiers. Use multiple query variants per platform to maximize coverage and avoid blind spots.

### Search Query Templates

Replace `[PRODUCT]`, `[BRAND]`, and `[KEY_FEATURE]` with actual values.

```
# Reddit (community forums)
site:reddit.com "[PRODUCT]"
site:reddit.com "[BRAND] [PRODUCT]"
"[PRODUCT]" reddit review experience

# Amazon (adapt TLD for target market)
amazon.com "[PRODUCT]" review
amazon.de "[PRODUCT]" bewertung
amazon.co.uk "[PRODUCT]" review
# If ASIN is known: amazon.de/dp/[ASIN]

# Retail platforms (adapt to category)
"[PRODUCT]" sephora OR douglas OR notino review
"[PRODUCT]" iherb OR myprotein review
"[PRODUCT]" mediamarkt OR saturn bewertung

# General review search (English)
"[PRODUCT]" review honest experience
"[PRODUCT]" "does it work" OR "before and after" OR "week [n]"
"[PRODUCT]" pros cons

# General review search (German)
"[PRODUCT]" erfahrungen OR bewertung OR testbericht
"[PRODUCT]" erfahrungsbericht 2024 OR 2025 OR 2026

# General review search (French)
"[PRODUCT]" avis OR test OR commentaires

# General review search (Spanish / Italian)
"[PRODUCT]" opiniones OR opinioni OR recensione

# General review search (Dutch)
"[PRODUCT]" ervaringen OR review

# Social / video
"[PRODUCT]" youtube review
"[PRODUCT]" tiktok
"[PRODUCT]" instagram honest review

# Key ingredient or technology (if applicable)
"[KEY_FEATURE]" review skincare OR supplement OR product
```

### Additional Search Strategies
- Search for the product's **ASIN** (Amazon), **PZN** (German pharma), or **EAN barcode** if known
- Search for the **product line name** separately if it differs from the individual product name
- Search for **common misspellings** of the product name
- Search for **competitor comparisons**: `"[PRODUCT]" vs OR compared`
- Try **image search** on Google for before/after photos (signals real user content)

**Languages to cover:** Always cover the product's primary market language. For European products: German, English, French; for global products add Spanish and Italian.

---

## Step 4 — Review Extraction & Translation

For each platform where reviews are found:

1. **Record the aggregate star rating** (e.g., 4.2/5 from 234 reviews)
2. **Collect a sample of individual written reviews** — aim for at least 10–20 per platform, prioritizing:
   - Verified purchase badges
   - Detailed reviews (not just "great product" or "doesn't work")
   - Recent reviews (within 12 months preferred)
3. **Translate** non-target-language reviews to a common working language (English recommended)
4. **Tag each review:** Positive / Neutral / Negative
5. **Extract recurring themes** — group mentions by topic:

### Universal Theme Categories

| Theme Area | Positive signals | Negative signals |
|---|---|---|
| Efficacy | Works as promised, visible results | No effect, overhyped, doesn't match claims |
| Speed of results | Fast results, noticeable quickly | Takes too long, no change after X weeks |
| Texture / usability | Pleasant texture, absorbs well, easy to use | Too greasy, sticky, hard to apply |
| Tolerability | Gentle, no irritation, suitable for sensitive skin | Caused breakout, irritation, allergic reaction |
| Value for money | Worth the price, good value | Too expensive, not worth it |
| Packaging | Hygienic, practical, travel-friendly | Wasteful, flimsy, hard to dispense |
| Scent | Pleasant or neutral | Strong, artificial, off-putting |
| Availability | Easy to find, widely available | Hard to find, out of stock |

Add category-specific themes as needed (e.g., battery life for electronics, taste for food).

---

## Step 5 — Sentiment Scoring per Source

For each platform with at least **10 reviews**, calculate a source-level score.

### Option A — Star Rating Conversion (quick)
If only aggregate star ratings are available:

```
Source Score (0–10) = (avg_stars / max_stars) × 10
Example: 4.2 / 5 × 10 = 8.4
```

### Option B — Review Text Scoring (thorough)
If review texts are available:

```
Source Score (0–10) = (weighted_positive - weighted_negative) / total_reviews × 10
```

Where:
- `weighted_positive` = count of positive reviews × 1.0
- `weighted_negative` = count of negative reviews × 1.0
- `neutral` reviews count as 0.5 positive

### Trust Weights per Tier

| Tier | Platform type | Weight multiplier |
|---|---|---|
| 1 | Community forums (Reddit, specialized) | ×2.0 |
| 2 | Verified retail (Amazon, major e-commerce) | ×1.5 |
| 3 | Specialist retail (Sephora, MediaMarkt, iHerb) | ×1.2 |
| 4 | General review aggregators (Trustpilot, Testberichte) | ×1.0 |
| 5 | Social & video (YouTube, TikTok) | ×0.8 |
| 6 | Brand-owned testimonials | ×0.2 |

**Minimum data threshold:** Do not score a source with fewer than 10 reviews. Mark it as "Insufficient data."

---

## Step 6 — Composite Score Calculation

Aggregate all source scores into one final weighted composite score.

```
Composite Score = Σ(Source Score × Source Weight) / Σ(Source Weights)
```

Only include sources with sufficient data (≥10 reviews) in the calculation.

### Score Interpretation

| Score | Sentiment Label | What it means |
|---|---|---|
| 0.0 – 2.0 | Very Bad | Widespread dissatisfaction; product fails its core promise |
| 2.1 – 4.0 | Poor | More negative than positive; notable recurring complaints |
| 4.1 – 6.0 | Mixed | Divided opinions; works for some but not others |
| 6.1 – 8.0 | Good | Generally positive; minor complaints; delivers for most users |
| 8.1 – 9.5 | Excellent | Strong praise; high repurchase intent; few negatives |
| 9.6 – 10.0 | Superb | Near-universal acclaim; cult product status |

---

## Step 7 — Null Result Handling

When fewer than 10 independent reviews exist across all sources combined, **do not produce a sentiment score**. Report honestly and fall back to a proxy assessment.

### Null Result Protocol

1. List every source checked with its status: Not listed / Listed but no reviews / Reviews found (n=X)
2. State: **Consumer Sentiment Score: N/A — Insufficient independent data**
3. Diagnose why data is missing:
   - Product too recently launched (< 3 months)
   - Sold exclusively direct-to-consumer, not on major retail platforms
   - Niche product with small target audience
   - Brand suppresses or does not enable third-party reviews
4. Calculate a **Brand Credibility Proxy Score** (see below)
5. Set a re-run date (typically 3–6 months from analysis date)

### Brand Credibility Proxy Score

| Factor | What to assess | Weight |
|---|---|---|
| Scientific / technical credibility | Peer-reviewed studies, certifications, patents, years of R&D | 25% |
| Claim quality | Study size, methodology transparency, absence of cherry-picking | 25% |
| Market accessibility | Listed on mainstream retail platforms | 20% |
| Organic social proof | Unprompted forum/Reddit mentions, no brand affiliation | 20% |
| Brand track record | Overall brand reputation; reviews of comparable products | 10% |

Score each factor 0–10, then apply weights for a composite proxy score.

---

## Key Principles

1. **Multi-source** — never base a score on a single platform; diversity of sources reduces bias
2. **Multi-language** — reviews exist in the product's primary market language; always search in the local language
3. **Source weighting** — not all reviews carry equal trust; organic community voices > verified retail > brand content
4. **Null transparency** — a missing score is more honest than a fabricated one; absence of reviews is itself a signal
5. **Claim scrutiny** — always read the fine print in brand efficacy claims (sample size, subset of participants, study sponsor)
6. **Iterative** — consumer sentiment changes over time; re-run after major launches, reformulations, or campaigns
7. **Parallel search** — run multiple platform searches simultaneously to save time and avoid anchoring bias

---

## Analysis Template

Copy this block into a new file: `sentiment_[BRAND]_[PRODUCT].md`

```markdown
# [BRAND] [PRODUCT NAME] — Consumer Sentiment Analysis

**Product:** [Full product name]  
**Brand:** [Brand name]  
**Category:** [e.g., skincare, food supplement, electronics]  
**Key claim:** [The brand's main efficacy/performance promise]  
**Analysis date:** [YYYY-MM-DD]  
**Analyst:** [Name or team]

---

## Step 1 — Product Fact Sheet

- **Core technology / active ingredient / key feature:** [e.g., Thiamidol, 10,000 mAh battery, live bacteria strains]
- **Main claim:** [Exact quote or paraphrase of brand's promise]
- **Claim caveats:** [e.g., based on top 33% of participants, n=X, internal study]
- **Launch date / market:** [e.g., 2025, Germany/Europe]
- **Price range:** [e.g., €XX – €XX]
- **Where sold:** [e.g., brand website, Amazon.de, dm, Douglas]

---

## Step 2 — Sources Checked

| Platform | URL searched | Status | # Reviews | Avg. Rating |
|---|---|---|---|---|
| Reddit | site:reddit.com "[PRODUCT]" | [Found / Not found] | [n] | [N/A] |
| Amazon.de | amazon.de/dp/[ASIN] or search | [Found / Not found] | [n] | [X/5] |
| Amazon.com | amazon.com search | [Found / Not found] | [n] | [X/5] |
| Amazon.co.uk | amazon.co.uk search | [Found / Not found] | [n] | [X/5] |
| [Retailer 1] | [URL] | [Found / Not found] | [n] | [X/5] |
| [Retailer 2] | [URL] | [Found / Not found] | [n] | [X/5] |
| [Retailer 3] | [URL] | [Found / Not found] | [n] | [X/5] |
| Trustpilot | trustpilot.com/review/[brand] | [Found / Not found] | [n] | [X/5] |
| Testberichte.de | testberichte.de search | [Found / Not found] | [n] | [X/5] |
| YouTube | youtube search "[PRODUCT] review" | [Found / Not found] | [n] | [N/A] |
| TikTok | tiktok search #[PRODUCT] | [Found / Not found] | [n] | [N/A] |
| Brand website | [brand URL] | [Found / Not found] | [n] | [X/5] |

---

## Step 3 — Key Themes Observed

**Positive themes:**
- [Theme 1: e.g., "Fast visible results — mentioned in X% of positive reviews"]
- [Theme 2]
- [Theme 3]

**Negative themes:**
- [Theme 1: e.g., "Price too high for results delivered — mentioned in X% of negative reviews"]
- [Theme 2]
- [Theme 3]

---

## Step 4 — Source Scores

| Source | # Reviews | Raw Score (0–10) | Trust Weight | Weighted Score |
|---|---|---|---|---|
| Reddit | [n] | [X] | ×2.0 | [X] |
| Amazon.de | [n] | [X] | ×1.5 | [X] |
| Amazon.com | [n] | [X] | ×1.5 | [X] |
| [Retailer 1] | [n] | [X] | ×1.2 | [X] |
| [Retailer 2] | [n] | [X] | ×1.2 | [X] |
| Trustpilot | [n] | [X] | ×1.0 | [X] |
| Testberichte.de | [n] | [X] | ×1.0 | [X] |
| YouTube/TikTok | [n] | [X] | ×0.8 | [X] |
| Brand website | [n] | [X] | ×0.2 | [X] |
| **TOTAL** | | | | **[Σ weighted] / [Σ weights]** |

---

## Step 5 — Final Score

**Consumer Sentiment Score: [X.X / 10]**  
*or* **N/A — Insufficient data** *(fewer than 10 independent reviews across all sources)*

**Sentiment label:** [Very Bad / Poor / Mixed / Good / Excellent / Superb]

**Brand Credibility Proxy Score (complete only if Consumer Score = N/A):**

| Factor | Score (0–10) | Weight | Weighted |
|---|---|---|---|
| Scientific / technical credibility | [X] | 25% | [X] |
| Claim quality | [X] | 25% | [X] |
| Market accessibility | [X] | 20% | [X] |
| Organic social proof | [X] | 20% | [X] |
| Brand track record | [X] | 10% | [X] |
| **Proxy Score** | | | **[X.X / 10]** |

---

## Step 6 — Summary & Recommendation

[2–4 sentences: What do consumers say overall? Does the product live up to its claims? Who is it best / worst suited for?]

**Data completeness:** [e.g., "Strong — 200+ reviews across 5 platforms" / "Weak — fewer than 20 reviews total"]  
**Re-run recommended:** [Yes / No] — [Reason and suggested date]
```
