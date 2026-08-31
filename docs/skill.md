# Skill Reference: Consumer Product Sentiment Analysis

**Skill ID:** `consumer-sentiment-report`  
**Version:** 1.0 · **Proven on:** Eucerin Sun Oil Control SPF 50+ · **Date:** 2026-08-31

---

## Purpose

Given a product name and brand, produce a trust-weighted consumer sentiment score (0–10) and three management-ready output files by scraping and analysing independent reviews across the web.

---

## Trigger

```
"Run a sentiment analysis on [Brand] [Product]"
"Score consumer sentiment for [product name]"
"Analyse reviews for [product] and give me a score"
```

---

## Inputs

| Input | Required | Example |
|---|---|---|
| Product name | ✅ | `Eucerin Sun Oil Control Gel-Cream SPF 50+` |
| Brand | ✅ | `Eucerin` |
| Category | ✅ | `skincare / sunscreen` |
| Primary market language | optional | `German / English` |
| Output format | optional | `pptx + html + md` (default: all) |

---

## Prerequisites

```bash
pip3 install python-pptx Pillow requests markdown
```

---

## The 7 Steps

### 1 · Product Understanding
Fetch the brand's product page. Extract:
- Full name, line, category, target audience
- Key actives / ingredients / features
- All efficacy and performance claims
- Caveats: sample size, in vitro vs. in vivo, cherry-picked subsets, sponsored studies
- Launch date, price, markets

**Tools:** `web_fetch`, `web_search`

---

### 2 · Source Mapping

| Tier | Type | Examples | Weight |
|---|---|---|---|
| 1 | Community forums | Reddit (category subreddits), MakeupAlley | ×2.0 |
| 2 | Verified retail | Amazon (.de .com .co.uk .fr .it .es .be), ShopApotheke | ×1.5 |
| 3 | Specialist retail | Douglas, Notino, Flaconi, Sephora, LookFantastic, iHerb | ×1.2 |
| 4 | Review aggregators | Testberichte.de, Trustpilot, DermApproved, Beautypedia | ×1.0 |
| 5 | Social / video | YouTube, TikTok, Instagram | ×0.8 |
| 6 | Brand-owned | Brand website testimonials | ×0.2 |

---

### 3 · Parallel Web Scraping

Run all queries simultaneously. Key templates:

```
# Community
site:reddit.com "[PRODUCT]"
site:reddit.com "[BRAND] [PRODUCT]"

# Retail (German)
amazon.de "[PRODUCT]" bewertung
"[PRODUCT]" shopapotheke OR douglas OR notino erfahrungen

# Retail (English)
amazon.com "[PRODUCT]" review
"[PRODUCT]" sephora OR lookfantastic review

# Multilingual
"[PRODUCT]" avis          (French)
"[PRODUCT]" opiniones     (Spanish)
"[PRODUCT]" opinioni      (Italian)
"[PRODUCT]" ervaringen    (Dutch)

# Expert / blog
"[PRODUCT]" "[KEY_INGREDIENT]" review honest
```

Also search: ASIN, PZN, product line name, key technology name.

---

### 4 · Review Extraction & Tagging

For each source with reviews:
- Record aggregate star rating + review count
- Extract 10–20 written reviews (prefer verified, recent, detailed)
- Translate non-English reviews
- Tag each: **Positive / Neutral / Negative**
- Group into positive themes list + negative themes list with representative quotes

---

### 5 · Source Scoring

```
Source Score (0–10) = (avg_stars / 5) × 10
```

For text-only sources (Reddit, blogs):
```
Source Score = (positive - negative) / total × 10
```

Minimum 10 reviews required to score a source. Below threshold → mark "Insufficient data".

---

### 6 · Composite Score

```
Composite = Σ(Source Score × Trust Weight) / Σ(Trust Weights)
```

| Score | Label |
|---|---|
| 0 – 2.0 | Very Bad |
| 2.1 – 4.0 | Poor |
| 4.1 – 6.0 | Mixed |
| 6.1 – 8.0 | Good |
| 8.1 – 9.5 | Excellent |
| 9.6 – 10.0 | Superb |

---

### 7 · Claim Verification

For each brand claim, produce a verdict:

| Symbol | Meaning |
|---|---|
| ✅ CONFIRMED | Consumer evidence consistently supports the claim |
| ⚠️ PARTIAL / CONDITIONAL | Mostly true with notable exceptions |
| ❌ UNCONFIRMED | No independent consumer confirmation; often in vitro or cherry-picked |
| ℹ️ SURVEY | Based on brand survey — methodology not independently verified |

---

## Null Result Protocol

If fewer than 10 independent reviews exist across all sources:

1. State: **Consumer Sentiment Score: N/A — Insufficient data**
2. List every source checked and why it had no data
3. Produce a **Brand Credibility Proxy Score** instead:
   - Scientific credibility 25%
   - Claim quality 25%
   - Market accessibility 20%
   - Organic social proof 20%
   - Brand track record 10%
4. Recommend re-run date (typically 3–6 months post-launch)

---

## Output Files

### `sentiment_[BRAND]_[PRODUCT].md`
Full structured analysis: fact sheet · sources table · themes · per-source scores · composite calculation · claim verification · audience fit

### `Summary.md`
~2 page executive summary: score callout · data table · top themes · claims reality check · 5 strategic conclusions

### `Summary.html`
Self-contained HTML rendered from `Summary.md`:
- Product image embedded as base64
- Branded header + score callout
- Styled tables, blockquotes, responsive layout
- Open directly in any browser — no server needed

```python
import markdown, base64
body = markdown.markdown(md_text, extensions=['tables', 'nl2br', 'sane_lists'])
# Wrap with CSS template + embedded product image
```

### `[BRAND]_[PRODUCT]_Sentiment_[Theme].pptx`
9-slide management PowerPoint:

| # | Slide |
|---|---|
| 1 | Title — product image, score badge |
| 2 | Product Overview + Methodology |
| 3 | Data Sources table |
| 4 | Sentiment Score + breakdown |
| 5 | What Consumers Love |
| 6 | What Consumers Flag |
| 7 | Brand Claims vs. Reality |
| 8 | Strategic Conclusions + scorecard |
| 9 | Audience Fit (Best For / Not Ideal For) |

---

## Product Image Acquisition

```python
import requests, re
headers = {'User-Agent': 'Mozilla/5.0'}
r = requests.get(brand_product_url, headers=headers, verify=False)
imgs = re.findall(r'https?://[^"\'> ]+(?:jpg|jpeg|png|webp)', r.text, re.IGNORECASE)
for url in imgs:
    resp = requests.get(url, headers=headers, verify=False)
    if resp.status_code == 200 and len(resp.content) > 5000:
        with open('product.jpg', 'wb') as f:
            f.write(resp.content)
        break
```

---

## Time Estimate

| Phase | Time |
|---|---|
| Steps 1–3 (research + scraping) | 3–8 min |
| Steps 4–6 (scoring) | 2–3 min |
| Output generation (all 3 files) | 2–4 min |
| **Total** | **~10–15 min per product** |

---

## Re-use Checklist

- [ ] Product name and brand defined
- [ ] Brand website product page URL known
- [ ] Primary market language identified
- [ ] `python-pptx Pillow requests markdown` installed
- [ ] Output folder writable
- [ ] Product has been on market ≥ 3 months (else expect N/A result)

---

*→ See [use-case.md](use-case.md) for a fully worked example*  
*→ See [methodology.md](methodology.md) for the MSCSS scoring model in depth*  
*→ See [outputs.md](outputs.md) for output customisation options*
