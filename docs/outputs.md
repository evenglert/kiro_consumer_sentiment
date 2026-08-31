# Outputs Guide

> How to generate, customise, and use each deliverable produced by the skill

---

## Overview

Every run of the Consumer Sentiment Analysis Skill produces four files:

| File | Audience | Purpose |
|---|---|---|
| `sentiment_[BRAND]_[PRODUCT].md` | Analyst | Full scored data, sources, quotes, all evidence |
| `Summary.md` | Manager / executive | ~2 page distillation of key findings |
| `Summary.html` | Browser / email | Self-contained HTML — open directly, no dependencies |
| `[BRAND]_[PRODUCT]_Sentiment_[Theme].pptx` | Meeting / presentation | 9-slide management deck |

---

## Output 1 · Full Analysis `.md`

**Filename:** `sentiment_[BRAND]_[PRODUCT].md`  
**Example:** [`sentiment_eucerin_oil_control_sun_gel.md`](../outputs/sentiment_eucerin_oil_control_sun_gel.md)

### What's in it

- **Step 1** — Product fact sheet (actives, claims, launch, price, caveats)
- **Step 2** — Sources table: platform · URL · status · review count · avg rating
- **Step 3** — Positive themes with representative quotes
- **Step 3** — Negative themes with representative quotes + context
- **Step 4** — Per-source score table with trust weights
- **Step 4** — Composite score calculation shown explicitly
- **Step 5** — Claim verification table (✅ / ⚠️ / ❌)
- **Step 6** — Audience fit (best for / not ideal for)
- **Step 6** — Sources list with URLs

### When to use it

Internal reference. Audit trail. Basis for the other three outputs. Share with research teams.

---

## Output 2 · Executive Summary `.md`

**Filename:** `Summary.md`  
**Example:** [`Summary.md`](../outputs/Summary.md)

### What's in it

1. Score callout (large, prominent)
2. Product at a glance (table)
3. Data collected (platform · reviews · rating)
4. Top positive themes (numbered)
5. Top negative themes (numbered)
6. Brand claims reality check (table)
7. MSCSS score breakdown (table with weights)
8. 5 strategic conclusions
9. Methodology footnote

### When to use it

Share with brand managers, marketing leads, product owners. Readable in 3 minutes. Can be pasted into Confluence, Notion, or any markdown-rendering tool.

---

## Output 3 · HTML Report

**Filename:** `Summary.html`  
**Example:** [`Summary.html`](../outputs/Summary.html)

### What's in it

All of `Summary.md`, rendered with:
- Product image embedded as base64 (no external dependencies)
- Eucerin-branded header (dark blue gradient)
- Large score callout section (green badge)
- Styled tables with alternating rows and colour-coded headers
- Blockquotes for consumer voice
- Responsive layout (collapses on mobile)

### When to use it

Email attachment. Stakeholder briefing. Browser-based review. No PowerPoint needed.  
**Open directly:** `xdg-open Summary.html` (Linux) or double-click in file manager.

### How it is generated

```python
import markdown, base64

with open('Summary.md') as f:
    md_text = f.read()

with open('product.jpg', 'rb') as f:
    img_b64 = base64.b64encode(f.read()).decode()

body = markdown.markdown(md_text, extensions=['tables', 'nl2br', 'sane_lists'])

html = f"""<!DOCTYPE html>
<html>
<head>
  <style>
    /* brand palette + responsive table styles */
  </style>
</head>
<body>
  <header class="page-header">
    <img src="data:image/jpeg;base64,{img_b64}" />
    <div class="score-badge">8.1 / 10 — EXCELLENT</div>
  </header>
  <div class="container">{body}</div>
</body>
</html>"""
```

---

## Output 4 · PowerPoint Presentation

**Filename:** `[BRAND]_[PRODUCT]_Sentiment_[Theme].pptx`  
**Example:** [`Eucerin_Oil_Control_Sentiment_Sun_Theme.pptx`](../outputs/Eucerin_Oil_Control_Sentiment_Sun_Theme.pptx)

### Slide Structure

| Slide | Title | Key elements |
|---|---|---|
| 1 | Title | Product image · score badge · brand · date · key metrics |
| 2 | Product Overview | Fact sheet table · 7-step methodology |
| 3 | Data Sources | Full platform table: status / review count / rating / tier |
| 4 | Sentiment Score | Large score · colour scale · per-source breakdown table |
| 5 | What Consumers Love | 7 positive themes with quotes · consumer voice sidebar |
| 6 | What Consumers Flag | 5 negative themes with context · minority callout box |
| 7 | Brand Claims vs. Reality | Claim · verdict badge · consumer evidence |
| 8 | Strategic Conclusions | 5 numbered takeaways · scorecard sidebar |
| 9 | Audience Fit | Best For vs. Not Ideal For · two-column visual |

### Themes available

| Theme | File suffix | Palette |
|---|---|---|
| Eucerin Blue (original) | `_Report` | `#005C9E` blue · white · green/red |
| Eucerin Sun Orange | `_Sun_Theme` | `#F49E2B` orange · `#003A78` blue · warm sand |

### How to create a new theme

Modify these colour constants at the top of the generation script:

```python
PRIMARY    = RGBColor(0xF4, 0x9E, 0x2B)  # header background
SECONDARY  = RGBColor(0x00, 0x3A, 0x78)  # accent / footer
HIGHLIGHT  = RGBColor(0xFE, 0xF4, 0xE0)  # light tint / row alternation
TEXT_DARK  = RGBColor(0x1C, 0x2C, 0x3E)  # body text
BACKGROUND = RGBColor(0xFA, 0xF6, 0xEF)  # slide background
```

Then adjust `BASE_SIZE` to change all font sizes proportionally:
```python
BASE_SIZE = 11  # increase for larger fonts; decrease for more content per slide
```

### Dependencies

```bash
pip3 install python-pptx Pillow
```

---

## Customisation Tips

### Changing the product image

Replace `product.jpg` in the `assets/` folder before running. The image must be:
- At least 800×800 px (2000×2000 preferred for crispness)
- JPEG or PNG
- Named `product.jpg` (or update the filename in the script)

### Adding slides

Each slide is a self-contained block in the generation script. To add a slide, copy any existing block and modify the content. The helper functions (`add_rect`, `add_text`, `header_bar`, `footer`) handle all positioning.

### Generating multiple themes in one run

```python
for theme_name, palette in themes.items():
    prs = build_presentation(palette)
    prs.save(f'{BRAND}_{PRODUCT}_Sentiment_{theme_name}.pptx')
```

---

## File Sizes (Reference)

| File | Typical size |
|---|---|
| `sentiment_[...].md` | 10–15 KB |
| `Summary.md` | 4–6 KB |
| `Summary.html` | 90–110 KB (includes base64 image) |
| `[...].pptx` | 100–120 KB |

---

*← [Use Case](use-case.md) · ← [Methodology](methodology.md) · ← [Skill Reference](skill.md)*
