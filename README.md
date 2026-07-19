# Customer Churn Analysis — SQL + Python

End-to-end customer churn analysis project built using **SQLite, Python (Pandas/NumPy), and data visualization (Matplotlib/Seaborn)**. The project covers data extraction from a relational database, cleaning, feature engineering, exploratory data analysis, and key business KPIs to understand why customers churn.

## 📊 Project Overview

Customer data is stored across 3 relational tables in a SQLite database (`customer_churn.db`) — customer details, subscription info, and support tickets. This project merges, cleans, and analyzes this data to calculate churn metrics and identify patterns behind customer attrition.

## 🛠️ Tools & Technologies

- **Python** — Pandas, NumPy
- **SQL** — SQLite3
- **Data Visualization** — Matplotlib, Seaborn
- **Environment** — Jupyter Notebook

## 📁 Repository Structure

```
├── churn_analysis.ipynb        # Main analysis notebook
├── customer_churn.db           # Source SQLite database (3 tables)
├── exported_churn_data.csv     # Final cleaned & merged dataset
├── test_database.sqlite        # SQL practice queries (create/insert/aggregate)
└── README.md
```

## 🗄️ Database Schema

| Table | Description |
|---|---|
| `db_customer` | Customer demographics — name, country, state, gender, DOB |
| `db_subscription` | Subscription details — plan type, contract type, start/renewal/cancellation dates, monthly charges, CLTV, churn score |
| `db_support` | Support interactions — complaint dates, escalations, CSAT score |

## 🔧 Workflow

### 1. Data Import
- Connected to `customer_churn.db` using `sqlite3`.
- Queried `sqlite_master` to dynamically fetch all table names instead of hardcoding them.
- Looped through the tables and created a Pandas dataframe for each one (`df_db_customer`, `df_db_subscription`, `df_db_support`).
- Used `PRAGMA table_info()` to print out each table's columns and understand the schema before cleaning.

### 2. Data Cleaning

**`db_customer` table:**
- Renamed the `name` column to `customer_name` for clarity.
- Converted `dob` from `object` to `datetime` type.
- Standardized the `gender` column — inconsistent values like `Men`/`Women` were mapped to `Male`/`Female`.
- Found missing values in `country`. Built a `state → country` mapping from the rows where country *was* available, then used it to fill in the missing `country` values based on each customer's `state`.
- Dropped the `interests` and `pincode` columns since they weren't needed for the analysis.

**`db_subscription` table:**
- Converted all three date columns (`subscription_start_date`, `renewal_date`, `cancellation_date`) to `datetime` in one step.

**`db_support` table:**
- Dropped `col_1` and `comment` — unused/junk columns.
- Converted `complaint_date` to `datetime`.
- Since a single customer could have multiple complaints, first calculated `complaint_count` (total complaints per customer), then sorted by `complaint_date` and kept only the **latest complaint record per customer** (`drop_duplicates(keep='last')`) to avoid row duplication during the merge.

### 3. Data Merging
- Merged `db_subscription` (base table) with `db_customer` and the cleaned `db_support` on `customerid` using a **left join**.
- Verified `.shape` and `.nunique()` before and after merging to confirm no duplicate rows were introduced.
- Exported the final merged dataframe to `exported_churn_data.csv`.

### 4. Feature Engineering
| New Column | Logic |
|---|---|
| `churn_flag` | `cancellation_date` present hai to `1` (churned), warna `0` |
| `complaint_count` | Customer ke total complaints ka count |
| `tenure_days` | Churned hai to `cancellation_date - subscription_start_date`, warna `today - subscription_start_date` |
| `escalations` (binary) | `Y` ko `1`, baaki `0` me convert kiya correlation ke liye |
| `churn_risk` | `churn_score` ke basis par bucket — `<50` = Low, `50–69` = Medium, `≥70` = High (`np.select` se) |

### 5. KPIs Calculated
- **Churn Rate** = `churn_flag` ka mean × 100
- **Retention Rate** = 100 − Churn Rate
- **Churn by Plan Type** — groupby `plan_type`, mean churn %
- **Churn by State** — groupby `state`, total revenue + total users + churned users
- **Churn by Subscription Type** — groupby `subscription_type`, revenue + user counts
- **ARPU (Average Revenue Per User)** — mean of `monthly_charges`
- **Average Customer Tenure** — mean of `tenure_days`
- **Revenue at Risk** — sum of `monthly_charges` for churned customers only
- **Escalation Rate** — % of customers with `escalations == 'Y'`
- **Average Complaints per User** — total complaints ÷ unique customers
- **Escalation vs Churn Correlation** — `.corr()` between `escalations` and `churn_flag`

### 6. Visualization

**Matplotlib:**
- Monthly churn trend (line chart, cancellations grouped by month)
- Churn rate by `plan_type` (bar chart)
- Churn rate by `state` (bar chart)
- Churn rate by `gender` (bar chart)
- Churn rate by `contract_type` (bar chart)

**Seaborn:**
- Categorical columns (`plan_type`, `contract_type`, `churn_risk`) ko ordinal encoding (`Categorical.codes`) diya taaki correlation meaningful bane.
- Correlation heatmap (`escalations`, `churn_flag`, `churn_score`, `churn_risk`, etc.)
- Pair plot — sab numeric/encoded features ke beech relationship dekhne ke liye
- `catplot` (FacetGrid) — `plan_type` vs `monthly_charges`, `gender` se hue aur `churn_risk` se column-wise split

### 7. Pivot Tables
- Plan-type wise average churn rate
- Plan-type wise total revenue, unique customer count, aur mean churn rate — sab ek pivot table me combine

### 8. Bonus: SQL Practice (`test_database.sqlite`)
- Ek separate SQLite DB banaya, `FINAL_USERS` table create + insert kiya
- SQL query se data retrieve kiya (`SELECT *`)
- Aggregation query se country-wise total budget calculate kiya (`GROUP BY`)
- Yeh section pure SQL-in-Python skills demonstrate karne ke liye add kiya gaya.

### 9. Export
- Final cleaned & merged dataset ko `exported_churn_data.csv` me save kiya — yeh file Power BI/Excel me directly import ki ja sakti hai further reporting ke liye.

## 📈 Key Insights

- Churn rate and retention rate calculated across the customer base
- Customers with support escalations show a measurable correlation with churn
- Churn varies significantly by plan type and contract type (monthly vs annual)
- Revenue at risk quantified from churned customer segments

## ▶️ How to Run

```bash
git clone https://github.com/<your-username>/customer-churn-analysis-sql-python.git
cd customer-churn-analysis-sql-python
pip install -r requirements.txt
jupyter notebook churn_analysis.ipynb
```

## 📦 Requirements

```
pandas
numpy
matplotlib
seaborn
```

## 👤 Author

**Rajat Bareja**
Data Analyst | Final Year B.Tech CSE
[LinkedIn](https://linkedin.com/in/rajat-bareja-b98269394/)
