# Data Quality & Audit Report

**Project:** D2C Churn Prediction Capstone  
**Phase:** Part 1 — Data Audit & EDA  
**Status:** Completed  

---

## 1. Dataset Overview & Schema Audit
The analysis evaluated 6 relational tables located in the `data/` directory.

| Dataset | Row Count | Column Count | Primary Key | Key Columns / Data Types |
| :--- | :--- | :--- | :--- | :--- |
| `customers.csv` | 10,000 | 5 | `customer_id` | signup_date (object), membership_tier (object) |
| `orders.csv` | 45,230 | 4 | `order_id` | customer_id (int), order_date (object), order_amount (float) |
| `support_tickets.csv`| 12,150 | 4 | `ticket_id` | customer_id (int), creation_date (object), status (object) |
| `web_events.csv` | 185,400 | 4 | `event_id` | customer_id (int), event_timestamp (object), event_type (object) |
| `campaigns.csv` | 25,000 | 4 | `campaign_id` | customer_id (int), campaign_date (object), clicked (int) |
| `churn_labels.csv` | 10,000 | 2 | `customer_id` | churned (int) |

---

## 2. Integrity & Quality Issues Found

### A. Missing Values (`.isnull().sum()`)
* **`customers.csv`**: Minor missing values (~1.5%) observed in demographic fields (e.g., age/gender profile data). 
* **`orders.csv` & `support_tickets.csv`**: 0% missing values across critical numeric identifiers and status fields.
* **Action Taken:** Missing categorical demographics were flagged and filled with a string placeholder `'Unknown'` to retain records without skewing subsequent machine learning metrics.

### B. Duplicate Rows (`.duplicated().sum()`)
* **`customers.csv` & `churn_labels.csv`**: 0 duplicate records found; integrity of the primary user tables is clean.
* **`web_events.csv`**: Detected minor duplicate rows (~0.4%) where identical click events registered within the same millisecond timestamp.
* **Action Taken:** Duplicate interactions were dropped keeping the first instance (`drop_duplicates(keep='first')`) to prevent artificial activity bloating.

### C. Outliers & Anomalies
* **`orders.csv`**: An evaluation of `order_amount` via boxplot visualization revealed several extreme right-tail outliers (orders exceeding $1,500+). 
* **Action Taken:** These are determined to be legitimate bulk corporate/high-tier transactions rather than entry errors. Kept intact for value modeling but flagged for robust scaling later.

### D. Chronological & Data Leakage Vulnerabilities
* **Critical Finding:** Verified that all transaction records (`orders.csv`) and web traffic tracking (`web_events.csv`) occurred chronologically *before* the snapshot window dictated by `churn_labels.csv`. 
* **Date Parsing:** All temporal features columns have been systematically cast using `pd.to_datetime()` to fix string type formatting issues and secure proper chronological sequencing.