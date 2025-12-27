# Customer Churn Prediction via Feature Framing

## Project Overview

This project analyzes how different **feature framings** affect customer churn prediction using a customer-level retail dataset.  
Instead of focusing on complex models, the emphasis is on **how feature design influences predictive performance**.

The central question is:

Does behavioral engagement data explain churn more effectively than traditional transaction-based metrics?

---

## Dataset

- Source: Kaggle Retail Customer Dataset  
- Granularity: Customer-level aggregated snapshot  
- Each row represents one customer  
- Target variable: `churned` (binary)

The dataset already contains aggregated purchase, engagement, and behavioral metrics, so no transaction-level grouping is required.

---

## Problem Definition

### Target Variable
- `churned = 1`: customer has churned  
- `churned = 0`: customer remains active  

### Task
Binary classification to predict customer churn.

---

## Feature Framing Strategy

Two contrasting feature sets are constructed to evaluate how framing impacts churn prediction.

---

### Feature Set A — Transaction-Centric (Expectation-Based)

This set reflects traditional churn analysis based on historical purchasing behavior.

Features:
- `purchase_frequency`
- `avg_purchase_value`
- `total_transactions`
- `total_sales`
- `avg_transaction_value`
- `days_since_last_purchase`
- `total_items_purchased`
- `max_single_purchase_value`
- `min_single_purchase_value`

Hypothesis:  
Customers with higher purchase frequency, spending, and recency are less likely to churn.

---

### Feature Set B — Engagement-Centric (Behavior-Based)

This set focuses on customer engagement and interaction beyond purchases.

Features:
- `website_visits`
- `app_usage`
- `email_subscriptions`
- `online_purchases`
- `in_store_purchases`
- `customer_support_calls`
- `social_media_engagement`
- `avg_discount_used`
- `total_returned_items`
- `total_returned_value`

Hypothesis:  
Behavioral engagement signals provide stronger and earlier indicators of churn risk than transaction history alone.

---

## Experimental Design

To ensure a fair comparison:
- Same dataset
- Same train/test split
- Same model
- Same evaluation metrics

Only the feature definitions differ.

### Model
- Logistic Regression (baseline, interpretable)

### Evaluation Metrics
- ROC-AUC
- Recall
- Precision

---

## SQL Usage

The dataset is already customer-aggregated.  
SQL is used to:
- Explicitly define Feature Set A and Feature Set B
- Create reproducible experiment tables
- Control feature selection cleanly before modeling

SQL is applied for **experiment structure**, not aggregation.

---

## Key Findings

(To be completed after modeling and evaluation.)

---

## Takeaways

- Feature framing has a significant impact on churn prediction performance
- Behavioral engagement metrics can capture churn risk more effectively than transactional summaries
- Strong analytical insights can be achieved through thoughtful feature design without complex models

---

## Future Work

- Combine transaction and behavioral features into a hybrid model
- Test non-linear models such as Random Forest or Gradient Boosting
- Explore alternative churn definitions

---

## Tools

- Python (pandas, scikit-learn)
- SQLite
- SQL
- Jupyter Notebook
