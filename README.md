# Marketing Channel Attribution Analysis

A data analysis project examining multi-channel marketing performance for an online auction platform, with the goal of identifying which advertising channels are most efficiently driving user conversions (bids placed).

---

## Overview

The marketing team was running campaigns across five digital channels simultaneously and needed a principled way to evaluate their relative impact. This project answers that question by applying multiple attribution models and comparing what each one reveals — and conceals — about channel contribution.

**Dataset:** ~587,000 user touchpoint records covering a single month (July 2018), spanning impressions and conversions across Facebook, Paid Search, Online Video, Instagram, and Online Display.

---

## Project Structure

```
├── analysis/
│   └── marketing_attribution_analysis.ipynb   # Main analysis 
└── README.md
```

---

## What Was Done

### 1. Data Cleaning & Preparation
- Parsed and engineered time features from ISO 8601 timestamps (hour, day of week, date)
- Identified and removed a single extreme outlier (`conversion_value = 10,000,000`) that was distorting summary statistics
- Handled 9 missing values in the `conversion` column — all confirmed to be impressions with zero conversion value, safely filled as 0
- Detected and resolved duplicate records (exact and partial), validating that remaining partial duplicates represented distinct real events

### 2. Exploratory Data Analysis
- **Channel performance:** Compared channels on impressions, conversions, conversion rates, and average bid value
- **Temporal patterns:** Identified intra-day and day-of-week rhythms for both activity and conversions
- **Customer journeys:** Reconstructed per-user touchpoint sequences to understand single- vs multi-channel behavior, average path length, and time-to-conversion

### 3. Attribution Modeling
Applied and compared three rule-based attribution models:
- **First Touch** — full credit to the channel that first reached the user
- **Last Touch** — full credit to the channel that preceded conversion
- **Linear** — equal credit distributed across all touchpoints in the journey

---

## Key Findings

| Metric | Winner |
|---|---|
| Most total conversions | Facebook (5,300) |
| Highest conversion rate | Online Video (8.32%) |
| Most consistent across attribution models | Paid Search |
| Strongest day for conversions | Sunday |
| Peak conversion hour | Mid-day |
| Weakest day | Friday |

**The attribution models tell different stories:**
- Facebook dominates first touch and last touch due to volume, but its credit shrinks under linear attribution
- Online Video is systematically under-credited by rule-based models — it typically operates mid-funnel, rarely as opener or closer
- Paid Search is the top single-channel path (2,376 users) and performs consistently across all three models, suggesting it is genuinely active throughout the funnel
- Average bid value is nearly identical across channels (€379–€383), meaning channel choice influences *whether* someone bids, not *how much*

**32% of converting users touched multiple channels before placing their bid**, with an average of 3.62 touchpoints — confirming that no single attribution model tells the complete story.

---

## Recommendations

1. **Increase Online Video investment** — highest efficiency (8.32% conversion rate) despite ranking third on volume; likely under-funded
2. **Protect Paid Search budget** — most consistent channel across all attribution models and the dominant single-channel path
3. **Hold Facebook spend steady** — strong volume but average efficiency; scaling further without improving targeting is unlikely to yield proportional returns
4. **Adjust bid scheduling** — concentrate spend around Sunday and mid-day; pull back on Friday to improve efficiency at no additional cost

---

## Tools & Methods

- **Python** (pandas, numpy, matplotlib, seaborn)
- Data cleaning, feature engineering, deduplication
- Exploratory data analysis and visualization
- Rule-based marketing attribution (first touch, last touch, linear)
- Customer journey reconstruction

---

## Notes

This analysis was completed as a personal portfolio project. The dataset covers one month of marketing activity for an online auction platform and contains no personally identifiable information — users are represented only by anonymized cookie IDs.
