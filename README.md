# Sephora Customer–Product Mismatch Analysis  
### Identifying where customer-to-product matching breaks down — and which SKUs drive the largest dissatisfaction and value-risk exposure

Sephora does not manufacture most skincare products it sells. Its advantage comes from recommendation quality, merchandising, and customer-product matching.

This project analyzes where that matching system appears to fail.

Using ~500K Sephora skincare reviews, the analysis identifies which products systematically generate elevated dissatisfaction, which customer segments are most mismatched, and where recommendation or merchandising decisions may be creating unnecessary revenue risk.

---

## Project Overview

This project investigates customer dissatisfaction as a **routing and targeting problem**, rather than purely a product-quality problem.

The analysis focuses on three core questions:

- Which products generate disproportionate dissatisfaction?
- Which failures create the largest commercial exposure?
- Which SKUs should be prioritized for intervention, reduced visibility, or expanded promotion?

The project combines:
- customer-review analytics
- product segmentation
- risk normalization
- prioritization modeling
- operational recommendation frameworks

---

## Dataset

Dataset: [Sephora Products and Skincare Reviews (Kaggle)](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews)

Scope after filtering:
- ~379K skincare reviews
- Product-level review aggregation
- Customer skin-type segmentation
- Price-normalized product comparisons

### Key Fields Used

- Product category
- Review rating
- Skin type
- Product price
- Product size
- Loves count
- Brand
- Submission timestamp

---

## Methodology

### 1. Failure Event Construction

Reviews rated `1–2 stars` were classified as failure events.

```python
is_fail = (review_rating <= 2)
```

---

### 2. Category-Normalized Pricing

Products were normalized using `price-per-mL` percentile ranking within each skincare category.

This avoided misleading comparisons between inherently different product types.

---

### 3. Customer-to-Product Mismatch Framework

Products were grouped into four operational quadrants based on:

- relative demand (`loves_count`)
- relative satisfaction (`1 - fail_rate`)

| Quadrant | Interpretation | Suggested Action |
|---|---|---|
| Fix Routing | High visibility + elevated dissatisfaction | Improve customer-product matching |
| Reduce & Review | Lower visibility + elevated dissatisfaction | Reassess visibility and assortment |
| Expand Allocation | High visibility + strong satisfaction | Increase exposure |
| Surface & Promote | Lower visibility + strong satisfaction | Improve discoverability |

---

### 4. Value-at-Risk Modeling

The analysis estimates reviewed spend exposure associated with dissatisfied customers who became inactive after negative experiences.

Scenario ranges were anchored to conservative review-capture assumptions rather than aggressive extrapolation.

---

### 5. Volume-Adjusted Impact Prioritization

A counterfactual framework estimated how many failure events could potentially be avoided if a SKU performed at the portfolio baseline failure rate.

This helps separate:
- genuinely problematic products
from:
- products that simply have very large review volume.

---

## Key Findings

### 1. Most Dissatisfaction Was Concentrated in “Fix Routing” Products

Products with:
- very high visibility
- strong demand
- elevated dissatisfaction

accounted for over **66% of observed failure events**.

This pattern is more consistent with customer-product matching issues than uniformly poor product quality.

---

## Customer-to-Product Mismatch Matrix

Products were segmented into operational quadrants based on relative demand and satisfaction within their category.

The majority of observed dissatisfaction was concentrated in the **Fix Routing** segment — high-visibility products generating elevated failure rates.

![Mismatch Matrix](images/mismatch_matrix.png)

---

### 2. Customer Dissatisfaction Created Measurable Commercial Exposure

The analysis estimated reviewed spend exposure associated with customers who became inactive following negative product experiences.

Scenario ranges were anchored to conservative review-capture assumptions to avoid aggressive extrapolation.

---

## Value at Risk — Scenario Model

The scenario framework estimated between **$2.7M–$4.0M** in potential reviewed spend exposure associated with post-failure inactivity behavior.

![Value at Risk](images/value_at_risk.png)

---

### 3. Dissatisfaction Patterns Persisted Over Time

The analysis also examined how failure behavior evolved longitudinally across the skincare portfolio.

Tracking dissatisfaction over time helps distinguish isolated product issues from broader structural or category-level mismatches in customer-product targeting.

---

## Temporal Trend in Failure Rates

![Temporal Trend](images/temporal_trend.png)

---

### 4. A Small Set of High-Visibility Products Drove Outsized Failure Volume

Several highly promoted skincare products generated substantially more failure events than portfolio baselines would predict after adjusting for scale.

This suggests concentrated opportunities for reducing dissatisfaction through improved routing and customer guidance.

---

## Volume-Adjusted Impact Prioritization

A counterfactual baseline framework was used to identify products generating excess failure events relative to portfolio expectations.

This helps prioritize intervention opportunities based on operational impact rather than raw review volume alone.

![Volume Adjusted Impact](images/volume_adjusted_impact.png)

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook

---

## Repository Structure

```text
sephora-customer-product-mismatch-audit/
│
├── data/
├── images/
├── notebook/
│   └── sephora_mismatch_audit.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Conclusion

The findings suggest that customer dissatisfaction in skincare is not evenly distributed across products. Instead, a relatively concentrated group of highly visible SKUs appears to drive a disproportionate share of negative customer experiences and commercial exposure.

Rather than viewing these outcomes purely as product-quality failures, the analysis indicates that recommendation systems, merchandising choices, and customer-product matching may play a meaningful role in shaping dissatisfaction patterns at scale.
