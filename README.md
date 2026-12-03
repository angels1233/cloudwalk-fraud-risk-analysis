# Fraud Detection & Risk Analysis — CloudWalk Challenge

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## Overview

An exploratory data analysis (EDA) and fraud risk assessment developed for a CloudWalk technical challenge using a hypothetical dataset of 3,199 card-not-present (CNP) transactions. The project investigates behavioral and device-based risk indicators and proposes fraud prevention strategies.

## Objectives

- Investigate chargeback patterns across users and devices.
- Explore transaction velocity, transaction amounts and device usage.
- Identify potential suspicious behaviors and recommend risk controls.
- Propose a hybrid fraud detection architecture.

## Key findings

| Metric | Notebook result |
|---|---:|
| Transactions (reported dataset size) | 3,199 |
| Users with chargeback rate above 20% | 152 |
| Transactions flagged as rapid | 0.56% |

The analysis includes chargeback distributions, hourly transaction patterns, user/device risk relationships and a correlation heatmap. Risk indicators are not proof of fraud.

## Risk indicators

| Feature | Description |
|---|---|
| `user_cbk_rate` | User chargeback rate |
| `device_cbk_rate` | Device chargeback rate |
| `tx_rapido` | Rapid consecutive transactions |
| `flag_new_device_user` | New device for a user |
| `flag_many_users_device` | Device shared across users |
| `outlier_ts_amount` | Unusual transaction amount |
| `high_user_activity` | Unusual user activity |

## Proposed fraud prevention strategy

- Transaction velocity controls and adaptive authentication (3DS).
- Device fingerprinting and behavioral monitoring.
- Risk-based manual review and additional data collection.
- Supervised risk scoring with a feedback loop based on confirmed chargebacks.

```mermaid
flowchart TD
 A[Incoming transaction] --> B[Feature extraction]
 B --> C[Rule engine]
 C --> D[Machine learning risk score]
 D --> E{Decision layer}
 E --> F[Approve]
 E --> G[Review]
 E --> H[Decline]
```

## Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn and Jupyter Notebook.

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/fraud_risk_analysis.ipynb`. The original notebook expects `transactions_limpo.csv` in its working directory (normally `notebooks/`). The dataset is not included. Only use an authorized copy. Saved notebook outputs allow partial inspection without the dataset.

## Limitations and next steps

This is an exploratory analysis, not a deployed fraud detection system. No machine learning model was trained or evaluated. Proposed decision thresholds and expected improvements are unvalidated. Future work should include time-aware feature engineering to avoid target leakage, temporal validation, precision/recall evaluation and monitoring of fraud and approval rates.

## Author

Mateus Moura — [LinkedIn](https://www.linkedin.com/in/mateuseamoura/) | [GitHub](https://github.com/angels1233)

Independent technical challenge submission; not an official CloudWalk product.
