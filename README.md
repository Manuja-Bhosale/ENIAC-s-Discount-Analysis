
# ENIAC Discount Analysis

A data analysis project investigating whether product discounting is beneficial for ENIAC's revenue performance (2018).

---

## Overview

This project examines the relationship between discount rates and revenue at ENIAC, intending to answer a key business question:

> **Is it beneficial for ENIAC to discount products?**

The analysis covers data cleaning, correlation analysis, monthly revenue trends, and a category-level deep dive into top-performing product segments.

---

## Key Findings

- **81.9%** of the initial dataset was corrupted and required cleaning before analysis could begin.
- The correlation between Revenue and Discount % is **-0.30**, suggesting that higher discounts are weakly associated with lower revenue.
- The **top 3 product categories** — Storage, Smartphones, and Monitors — together drive **58% of total revenue**.
- A deep dive into the **Storage** category reveals product-level patterns between discounting and revenue performance.

---

## Project Structure

```
├── data/
│   ├── raw/            # Original, uncleaned dataset
│   └── cleaned/        # Processed dataset after data cleaning
├── notebooks/          # Analysis notebooks (EDA, correlation, category deep-dives)
├── visuals/            # Charts and graphs used in the presentation
├── ENIAC_Discount_Analysis.pptx   # Final presentation deck
└── README.md
```

---

## Analysis Steps

1. **Data Cleaning** — Identified and handled corrupted records (81.9% of raw data).
2. **Correlation Analysis** — Calculated the Revenue vs. Discount % correlation across the full dataset.
3. **Monthly Trend Analysis** — Visualized the monthly evolution of revenue alongside discount rates.
4. **Category Breakdown** — Identified the top 3 revenue-driving categories.
5. **Deep Dive: Storage** — Examined product-level discount and revenue patterns within the Storage category.

---

## Technologies Used

- Python (Pandas, Matplotlib / Seaborn)
- Jupyter Notebook
- PowerPoint (final presentation)

---

# Launch the analysis notebook
jupyter notebook notebooks/discount_analysis.ipynb
```

---

## Dataset

The dataset covers ENIAC's 2018 sales transactions. Due to significant data quality issues, a thorough cleaning pipeline was applied before any analysis.

> If the data is proprietary, note here that it is not included in this repository.

---

## Authors

- Your Name — [GitHub](https://github.com/Manuja-Bhosale)

---

