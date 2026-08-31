# 🌞 Sentiment_AI — Consumer Sentiment Analysis Skill

> **Translate any consumer product's web reviews into a scored, management-ready report in under 15 minutes.**

---

## What Is This?

Sentiment_AI is a reusable **Kiro AI skill** for scraping, scoring, and presenting consumer sentiment for any product sold or reviewed online.

You give it a product name. It gives you:

| Deliverable | Format | Description |
|---|---|---|
| Full analysis | `.md` | Sources, scores, themes, claim verification |
| Executive summary | `.md` + `.html` | Management-readable, self-contained with product image |
| Presentation deck | `.pptx` | 9-slide branded PowerPoint ready to present |

The skill was developed, tested, and proven in a single session on **Eucerin Sun Oil Control Gel-Cream SPF 50+** — scoring it **8.1 / 10 (Excellent)** from ~15,000 independent reviews.

---

## Quick Start

```
"Run a sentiment analysis on [Brand] [Product name]"
```

That's the trigger. The skill handles everything else — research, scraping, scoring, file generation.

**Requirements:**
```bash
pip3 install python-pptx Pillow requests markdown
```

---

## The Score: 0 → 10

| Score | Label | Meaning |
|---|---|---|
| 0 – 2 | Very Bad | Widespread dissatisfaction |
| 3 – 4 | Poor | More negative than positive |
| 5 – 6 | Mixed | Divided opinions |
| 7 – 8 | Good | Generally positive |
| 8 – 10 | **Excellent / Superb** | Strong praise, high repurchase intent |

Scores are **trust-weighted** — Reddit organic mentions count more than brand testimonials.

---

## Applied Use Case: Eucerin Sun Oil Control SPF 50+

> **Score: 8.1 / 10 — Excellent**

The skill was first applied to Eucerin's flagship Sun product for oily skin. Here's what it found across ~15,000 reviews on 7 platforms:

**Top positives:** Matte dry-touch finish · No white cast · Lightweight · Non-greasy · Works under makeup

**Top negatives:** Pilling for silicone-sensitive users · Alcohol Denat concerns · 14h claim overstated in heat

**Claim verdict:** Matte finish ✅ confirmed · 14h oil control ⚠️ partial · -86% oil reduction ❌ in vitro only

→ See the [full use case](docs/use-case.md) for all scores, sources, quotes, and claim analysis.

---

## Repository Structure

```
Sentiment_AI/
│
├── README.md                          ← You are here
│
├── docs/
│   ├── skill.md                       ← Reusable skill reference card
│   ├── use-case.md                    ← Eucerin applied example (full)
│   ├── methodology.md                 ← MSCSS deep dive
│   └── outputs.md                     ← Deliverables guide
│
├── outputs/
│   ├── Summary.md                     ← Executive summary (markdown)
│   ├── Summary.html                   ← Rendered HTML (self-contained)
│   ├── sentiment_eucerin_oil_control_sun_gel.md   ← Full analysis
│   └── Eucerin_Oil_Control_Sentiment_Sun_Theme.pptx  ← Branded deck
│
└── examples/
    └── sentiment_analysis_consumer_product.md    ← Blank template for any product
```

---

## How It Works — The 7 Steps

```
1. Product Understanding   →  Fact sheet from brand sources
2. Source Mapping          →  12 platforms, 5 trust tiers
3. Parallel Web Scraping   →  EN / DE / FR / IT / NL
4. Review Extraction       →  Translate · Tag · Theme
5. Source Scoring          →  Star ratings → 0–10 per platform
6. Weighted Composite      →  Trust-weighted final score
7. Claim Verification      →  ✅ / ⚠️ / ❌ per brand promise
```

Full methodology: → [docs/methodology.md](docs/methodology.md)

---

## Trust Weight System

Not all reviews are equal. The scoring system weights sources by independence and verification level:

| Tier | Source Type | Examples | Weight |
|---|---|---|---|
| 1 | Community forums | Reddit, MakeupAlley | ×2.0 |
| 2 | Verified retail | Amazon, ShopApotheke | ×1.5 |
| 3 | Beauty/specialist retail | Sephora, LookFantastic | ×1.2 |
| 4 | Review aggregators | Trustpilot, DermApproved | ×1.0 |
| 5 | Social / video | YouTube, TikTok | ×0.8 |
| 6 | Brand-owned | Brand website testimonials | ×0.2 |

---

## Key Principles

1. **Multi-source** — never score from a single platform
2. **Multi-language** — always search in the product's primary market language
3. **Null transparency** — a missing score is more honest than a fabricated one
4. **Claim scrutiny** — always read the fine print in brand efficacy claims
5. **Parallel search** — run all platform queries simultaneously
6. **Iterative** — re-run after launches, reformulations, or major campaigns

---

## Files in This Repo

| File | What it is |
|---|---|
| [`docs/skill.md`](docs/skill.md) | Complete skill instruction card — copy this to re-use |
| [`docs/use-case.md`](docs/use-case.md) | Full Eucerin analysis with all sources, scores, quotes |
| [`docs/methodology.md`](docs/methodology.md) | MSCSS scoring methodology explained in detail |
| [`docs/outputs.md`](docs/outputs.md) | How to generate and customise each output format |
| [`outputs/Summary.md`](outputs/Summary.md) | Executive summary for Eucerin Oil Control |
| [`outputs/Summary.html`](outputs/Summary.html) | Rendered HTML version (open in browser) |
| [`outputs/sentiment_eucerin_oil_control_sun_gel.md`](outputs/sentiment_eucerin_oil_control_sun_gel.md) | Full scored analysis |
| [`outputs/Eucerin_Oil_Control_Sentiment_Sun_Theme.pptx`](outputs/Eucerin_Oil_Control_Sentiment_Sun_Theme.pptx) | Management deck (Sun orange theme) |
| [`examples/sentiment_analysis_consumer_product.md`](examples/sentiment_analysis_consumer_product.md) | Blank template — fill in for any product |

---

## Adapting to Any Product

1. Open [`examples/sentiment_analysis_consumer_product.md`](examples/sentiment_analysis_consumer_product.md)
2. Copy the template section at the bottom into a new file: `sentiment_[BRAND]_[PRODUCT].md`
3. Fill in the `[PLACEHOLDERS]`
4. Run the skill with the trigger phrase
5. Collect your three output files

Supported categories: skincare · food & supplements · electronics · pharma/OTC · household · baby · pet · automotive

---

## Next Steps

To turn this skill into a full **Kiro autonomous agent**: wrap the skill in a Kiro agent definition file, add a `HeartbeatService` task to schedule periodic re-runs, persist scores to a lightweight store (JSON or SQLite) for delta detection, and wire a delivery tool (Slack MCP or email) to push reports when the composite score shifts beyond a set threshold. The skill logic, scoring, and output generation require no changes.

---

## Session Context

This skill and its first use case were built in a single Kiro CLI session on **31 August 2026**.  
Total time from product question to branded PowerPoint: **~35 minutes**.

---

*Built with Kiro CLI · MSCSS Methodology · Beiersdorf / Eucerin case study*
