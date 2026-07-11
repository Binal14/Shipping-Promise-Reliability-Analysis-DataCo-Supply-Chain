# Shipping Promise Reliability Analysis - DataCo Supply Chain

**Question:** Which shipping modes actually deliver on their promised delivery time - and where is the company's delivery-time estimate misleading customers?

## TL;DR

Standard Class is the *slowest* shipping mode in absolute terms, but the *only* one that reliably meets its own delivery promise. Second Class over-promises by nearly 2 full days on average - the worst gap of any tier - despite being marketed as a faster, premium option.

## Dataset

[DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) - ~180,000 order records with shipping, delivery, and financial fields.

## Methodology

1. **Descriptive statistics** on `Days for shipping (real)` - checked shape, spread, and outlier status before assuming anything about the distribution.
2. **Group comparison** across the 4 shipping modes on absolute shipping time.
3. **Reconciled a contradiction**: First Class showed the fastest absolute shipping time but the *worst* on-time delivery rate. Root cause - `Delivery Status` measures performance against the *scheduled/promised* days, not absolute speed.
4. **Built a `delta` metric** (`Days for shipping (real) − Days for shipment (scheduled)`) to directly quantify over/under-promising per order.
5. **One-way ANOVA + Tukey HSD post-hoc test** to confirm which shipping modes differ significantly on this delta.

## Key Findings

### 1. Absolute shipping time vs. promise-keeping are different questions

| Shipping Mode | Mean Actual Days | Mean Scheduled Days | Mean Delta (Real − Scheduled) |
|---|---|---|---|
| Same Day | 0.47 | 0 | +0.48 |
| First Class | 2.00 | 1 | +1.00 |
| Second Class | 3.99 | 2 | **+1.99** |
| Standard Class | 3.99 | 4 | **−0.004** |


### 2. Statistical confirmation

One-way ANOVA on `delta` across all four shipping modes:
- F-statistic: 23,246.05, p < 0.0001

Tukey HSD post-hoc confirms **every pairwise comparison is statistically significant** - all four shipping modes have genuinely different promise-keeping behavior, not just noise.

> Note: with ~180k orders, statistical significance was expected almost by default (large samples make even small differences detectable). The magnitude of the delta - not the p-value - is the actual business finding here.

### 3. Business implication

Second Class customers are likely paying a premium for a tier that under-delivers relative to its own promise by ~2 days - worse than even Standard Class, the cheapest/slowest tier, which is the only mode that reliably meets expectations. This is a customer-trust and delivery-estimate calibration issue, not a logistics-speed issue.

## Charts

![Screenshot](charts/actual_vs_scheduled.png)
![Screenshot](charts/delta_boxplot.png)
![Screenshot](charts/mean_delta_ranked.png)


## Repo structure

```
shipping-reliability-analysis/
├── README.md
├── notebook/
│   └── analysis.ipynb
├── charts/
│   ├── actual_vs_scheduled.png
│   ├── delta_boxplot.png
│   └── mean_delta_ranked.png
└── requirements.txt
```

## Tools

pandas, scipy, statsmodels, matplotlib, seaborn