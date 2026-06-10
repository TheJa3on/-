# Overseas Consumer Data Analysis — Amazon vs Etsy

**Live report:** https://theja3on.github.io/english-text-analysis/

A consumer review sentiment analysis project comparing Amazon (mass-produced) and Etsy (handmade) products across four product categories, with a localization strategy for the Korean market.

---

## Team

| Category | Member |
|---|---|
| Home Decor & Interior | 김민주 |
| Beauty & Wellness | 황다연 |
| Office Supplies | 박준서 |
| Kitchen & Cooking Gadgets | 우재성 |

---

## Methodology

### Data Collection

Reviews were collected from Amazon and Etsy (up to 100 reviews per product, 24 products total across 4 categories).

- **Amazon**: Scraped using Codex and additional scraping tools. Amazon frequently blocked data access, limiting the data pool.
- **Etsy**: Etsy blocked direct scraping, so the following prompt was used to reconstruct reviews in first-person from an AI assistant:

```
Go to [product URL] and collect 100 recent customer reviews.
Save as CSV with columns: reviewer_name, rating, date, title, body.

For the review body:
- If you can copy the exact text, do so word for word.
- If you cannot, rewrite it in FIRST PERSON as if YOU are the customer.
  Do NOT summarize — write it as a lived experience.

Rules:
- Use "I", "my", "me" — never "they" or "the reviewer"
- Match the original tone (angry = angry, enthusiastic = excited)
- Include specific details: features, usage duration, comparisons
- Never use generic filler like "overall quality is positive"
- Match the review length roughly

Output: UTF-8 CSV, body column in double quotes.
```

### Sentiment Scoring

After collection, each review was passed to an AI model to assign a sentiment value between **-1.0** (very negative) and **1.0** (very positive). The average sentiment score per product was then compared against the star rating average.

### Review Classification

Each review was classified into one of five categories:

| Category | Description |
|---|---|
| 물품의 질 | Product quality |
| 가성비 | Value for money |
| 내구도 | Durability |
| 디자인 | Design / aesthetics |
| 재구매 의향 | Repurchase intention |

---

## Key Findings

- Star ratings on Amazon tend to be inflated — sentiment scores revealed hidden dissatisfaction not visible from ratings alone.
- Etsy star ratings were more reliable and aligned closely with sentiment scores.
- **Amazon products**: customers prioritize 물품의 질 and 가성비 → market as affordable, practical, reliable.
- **Etsy products**: customers prioritize 물품의 질 and 디자인 → market as premium, handmade, gift-worthy.

### Korean Market Localization Framework

| Platform | Positioning | Fits |
|---|---|---|
| 쿠팡 | Affordable, mass-market | Amazon-type products (가성비 focus) |
| SSG닷컴 | Premium, quality-first | Etsy-type products (디자인 + 물품의 질 focus) |

---

## Data

The repository includes `index.html` which embeds 100 raw reviews for the **Washed Linen Tablecloth** (Etsy, Kitchen category) with AI sentiment scores and category classifications. The interactive report allows filtering by category, star rating, and sentiment.
