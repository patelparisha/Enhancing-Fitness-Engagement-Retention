# Enhancing Fitness Engagement and Retention with Wearable Device Analytics

Which wearable-device features actually drive performance, user satisfaction and engagement? We combined a wearable-device performance dataset with daily fitness-activity data to find the drivers of engagement and churn risk, and turned them into product, pricing and retention recommendations.

**Course:** BA815 (Fall 2025), Boston University
**Team project** (Team 12): Parisha P., Abbhinaya K., Kush V., Burak A.

## Data
Both CSVs are in the repository root (the notebook reads them from here):
- `wearable_health_devices_performance_upto_26june2025.csv`: [Wearable Health Devices Performance Analysis (Kaggle)](https://www.kaggle.com/datasets/pratyushpuri/wearable-health-devices-performance-analysis)
- `Activity.csv`: [Fitness Track Daily Activity Dataset (Kaggle)](https://www.kaggle.com/datasets/yaminh/fitness-track-daily-activity-dataset)

## Method
Data cleaning (duplicates, missing values, types), feature bundles (accuracy × battery), correlation analysis, price-tier and engagement-segment comparisons, and an OLS regression of device performance score (reported in the presentation).

## Findings (from the team presentation)
- The OLS model explained **65.5%** of the variance in device performance score.
- **Sleep-tracking accuracy** was the strongest positive technical driver. More sensors and higher heart-rate precision were negatively associated with performance (r = −0.695 and −0.616), which points to over-engineering.
- Battery life had only weak correlations with satisfaction (r = 0.107) and performance (r = 0.152).
- Mid-priced devices gave the best value. Premium devices overlapped with the upper-mid tier.
- High-engagement users averaged about 11,000 steps a day vs. about 3,500 for low-engagement users. The low-to-medium gap is the best target for retention nudges.

## Repository
```
notebooks/enhancing_fitness_engagement_retention.ipynb   cleaning, analysis and charts
report/team12_presentation.pdf                          final presentation
*.csv                                                   source datasets
```

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab.

---
Part of [Parisha Patel's portfolio](https://patelparisha.github.io) · [GitHub](https://github.com/patelparisha)
