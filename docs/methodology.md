# MSCSS — Multi-Source Consumer Sentiment Scoring

> The scoring model behind the Consumer Sentiment Analysis Skill

---

## The Problem This Solves

Brand-owned data is always biased. A single Amazon rating is too narrow. Reddit mentions are hard to quantify. YouTube reviews have no numeric signal.

MSCSS aggregates all of these into **one defensible, weighted number** by treating each source as a data point with a trust level — not as equal votes.

---

## The Five Core Principles

| # | Principle | Why it matters |
|---|---|---|
| 1 | **Multi-source** | A single platform can be manipulated, gated, or unrepresentative |
| 2 | **Multi-language** | Reviews exist in the product's primary market language — skipping it misses the main audience |
| 3 | **Null transparency** | A missing score is more honest than a fabricated one — absence of reviews is itself a signal |
| 4 | **Claim scrutiny** | Brand claims are marketing. Always read the footnote: n=?, in vitro?, top X% only? |
| 5 | **Iterative** | Sentiment changes. Re-run after launches, reformulations, and major campaigns |

---

## Source Tiers & Trust Weights

Sources are divided into six tiers based on two factors:  
**Independence** (no brand editorial control) and **Verification** (confirmed purchase).

```
Tier 1  Community forums     ×2.0   Highest trust
Tier 2  Verified retail      ×1.5
Tier 3  Specialist retail    ×1.2
Tier 4  Review aggregators   ×1.0
Tier 5  Social / video       ×0.8
Tier 6  Brand-owned          ×0.2   Lowest trust
```

### Why Reddit scores ×2.0

Reddit is the most independent signal available:
- Users have no commercial incentive to post
- Communities actively call out shills and sponsored content
- Criticism is tolerated and often upvoted
- Product mentions are incidental, not solicited

A single Reddit thread mentioning a product negatively carries more weight than 50 brand-curated testimonials.

### Why brand pages score ×0.2

Brand testimonials are:
- Editorially selected by the brand
- Often unverifiable as real purchases
- Never representative of negative experiences
- Subject to removal at any time

They are collected for completeness — but their weight in the final score is minimal.

---

## Scoring Formula

### Step 1: Source Score

**If star ratings are available (most retail platforms):**
```
Source Score (0–10) = (avg_stars / max_stars) × 10

Example: 4.6 / 5 × 10 = 9.2
```

**If only review text is available (Reddit, blogs):**
```
Source Score (0–10) = (weighted_positive - weighted_negative) / total × 10

Where:
  weighted_positive = count of positive reviews × 1.0
  weighted_negative = count of negative reviews × 1.0
  neutral reviews   = 0.5 positive
```

**Minimum threshold:** A source with fewer than 10 reviews is not scored. Mark as "Insufficient data."

---

### Step 2: Composite Score

```
Composite Score = Σ(Source Score × Trust Weight) / Σ(Trust Weights)
```

Only scored sources (≥10 reviews) enter the calculation.

**Worked example — Eucerin Sun Oil Control:**

| Source | Score | Weight | Weighted |
|---|---|---|---|
| Reddit | 5.8 | 2.0 | 11.6 |
| Amazon.com | 9.2 | 1.5 | 13.8 |
| Amazon.be | 9.0 | 1.5 | 13.5 |
| LookFantastic.it | 10.0 | 1.2 | 12.0 |
| DermApproved | 9.2 | 1.0 | 9.2 |
| Blog | 6.0 | 1.0 | 6.0 |
| Brand page | 9.2 | 0.2 | 1.84 |
| **Total** | | **8.4** | **67.94** |

```
67.94 / 8.4 = 8.09 → 8.1 / 10
```

---

## Interpreting the Score

| Range | Label | What it means in practice |
|---|---|---|
| 0 – 2.0 | Very Bad | Product fails its core promise. Widespread returns, anger, safety concerns. |
| 2.1 – 4.0 | Poor | More bad reviews than good. Notable recurring complaints unremedied by brand. |
| 4.1 – 6.0 | Mixed | Split opinion. Often works for a subset of users, fails for others. Usually a targeting mismatch. |
| 6.1 – 8.0 | Good | Generally positive. Minor complaints present but do not define the experience. |
| 8.1 – 9.5 | Excellent | Strong praise. Repurchase intent high. Negative reviews minority and predictable. |
| 9.6 – 10.0 | Superb | Cult product. Near-universal acclaim. Extremely rare. |

---

## The Null Result Protocol

### When to trigger it

Fewer than 10 independent reviews exist across all sources combined.

### What to do

1. List every source checked with status
2. State clearly: **Consumer Sentiment Score: N/A — Insufficient data**
3. Diagnose why: new launch / direct-only distribution / niche audience / brand suppression
4. Calculate a **Brand Credibility Proxy Score**
5. Set a re-run recommendation

### Brand Credibility Proxy Score

```
Proxy = Σ(Factor Score × Factor Weight)
```

| Factor | Weight | What to assess |
|---|---|---|
| Scientific credibility | 25% | Peer-reviewed studies, certifications, R&D years, patents |
| Claim quality | 25% | Sample size, methodology transparency, absence of cherry-picking |
| Market accessibility | 20% | Listed on mainstream retail platforms |
| Organic social proof | 20% | Unprompted forum mentions with no brand affiliation |
| Brand track record | 10% | Overall brand reputation on comparable products |

### Real-world example: Eucerin Probiom8

When this skill was first tested on Probiom8 (a new product launched in 2025/26), the result was:

```
Consumer Sentiment Score: N/A
Brand Credibility Proxy: 4.0 / 10
```

Not because the product was bad — but because **zero independent consumer reviews existed** across all 12 platforms searched. This was itself an insight: the product had strong science but no consumer traction yet.

---

## Claim Verification Framework

After producing the score, verify each brand claim individually:

```
For each claim:
  1. Find the exact text of the claim (brand website)
  2. Find the footnote / supporting data
  3. Search for independent consumer confirmation
  4. Assign verdict: ✅ / ⚠️ / ❌ / ℹ️
```

### Common brand claim patterns to flag

| Pattern | Flag |
|---|---|
| "X% improvement" | Check: in vitro? n=? top X% of subjects? |
| "clinically proven" | Check: who funded the study? what was the comparator? |
| "dermatologist recommended" | Check: survey size? was it compensated? |
| "X hours lasting" | Check: measured in controlled conditions or real use? |
| "suitable for sensitive skin" | Check: tested only for allergy, or for tolerance too? |

---

## What the Score Does Not Capture

- **Safety** — a product can score 9/10 and still have safety concerns not reflected in reviews
- **Long-term efficacy** — most reviews reflect short-term use
- **Rare adverse events** — severe reactions affect <1% of users and rarely surface in review volume
- **Regulatory status** — sentiment ≠ compliance
- **Reformulation** — a 2022 product formula may differ from the 2025 version being reviewed

Always note data collection date. Sentiment scores have a shelf life.

---

*← [Skill Reference](skill.md) · → [Outputs Guide](outputs.md)*
