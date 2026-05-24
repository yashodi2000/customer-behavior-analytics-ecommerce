# 🛒 E-Commerce Customer Behavior & Funnel Analysis

## 📘 Project Description

This project is an end-to-end data analytics case study focused on understanding customer behavior in an e-commerce platform. It analyzes how users interact with the platform, tracks their journey through the sales funnel (view → cart → purchase), and identifies key factors affecting conversion rates and revenue performance.

The goal is to convert raw event-level data into meaningful business insights that can support decision-making and improve overall business performance.

---

## 🎯 Business Problem

In e-commerce platforms, many users browse products but do not complete purchases. This leads to lost revenue and low conversion rates.

The main problem addressed in this project is:

> **Where and why do users drop off in the purchase funnel, and how can conversion be improved?**

---

## 📊 Objectives

- Understand user behavior across the customer journey
- Analyze funnel performance (view → cart → purchase)
- Identify drop-off points in the conversion process
- Determine top-performing products, brands, and categories
- Analyze user activity patterns over time
- Segment users based on behavior (buyers, abandoners, etc.)
- Generate business recommendations to improve revenue

---

## 📁 Dataset Description

The dataset contains event-level e-commerce user activity:

| Column | Description |
|---|---|
| `event_time` | Timestamp of user activity |
| `event_type` | Type of event: `view`, `cart`, or `purchase` |
| `product_id` | Unique product identifier |
| `brand` | Product brand name |
| `category_code` | Product category structure |
| `price` | Product price (USD) |
| `user_id` | Unique customer ID |
| `user_session` | Session identifier |

Each row represents a single user action.

---

## 🔢 KPI Definitions

| KPI | Definition | Formula |
|---|---|---|
| Total users | Unique users in the dataset | `nunique(user_id)` |
| Total sessions | Unique browsing sessions | `nunique(user_session)` |
| Total product views | Count of `view` events | `count(event_type == 'view')` |
| Total cart events | Count of `cart` events | `count(event_type == 'cart')` |
| Total purchases | Count of `purchase` events | `count(event_type == 'purchase')` |
| Total revenue | Revenue from purchase events only | `sum(price where event_type == 'purchase')` |
| Average order value | Average revenue per purchase | `total_revenue / total_purchases` |
| Conversion rate | Share of all users who purchased | `purchasing_users / total_users` |
| View-to-cart user rate | Users who carted vs. users who viewed | `cart_users / view_users` |
| Cart-to-purchase user rate | How efficiently carts become orders | `purchasing_users / cart_users` |
| Cart-to-purchase event rate | Purchase events vs. cart events | `total_purchases / total_carts` |
| Overall funnel conversion | Purchasing users vs. all viewed users | `purchasing_users / view_users` |

---

## 🧰 Tools & Technologies

- Python 3.9+
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## ⚙️ Data Cleaning & Processing Pipeline

To ensure the integrity of the downstream analysis, a strict cleaning pipeline is executed:

- **Deduplication** — Exact duplicate rows are removed to avoid artificial inflation of KPIs and funnel metrics.
- **Price Validation** — Non-positive and zero prices are filtered out.
- **Timestamp Standardization** — `event_time` is parsed as UTC-aware datetimes and localized to naive timezone formats for clean aggregation.
- **Feature Engineering** — Derived fields are generated for chronological grouping:
  - `event_date` (normalized date)
  - `event_month` (e.g., `2021-01`)
  - `event_day` (ordered categorical: Monday → Sunday)
  - `event_hour` (integer 0–23)
- **Null Imputation** — Missing values in categorical columns are replaced:
  - Missing `brand` → `"Unknown"`
  - Missing `category_code` → `"Unknown"`

---

## 🔄 Methodology

The notebook follows this structured workflow (11 sections):

1. **Business Understanding** — Define the problem, key questions, assumptions, and business value
2. **Understanding the Dataset** — Inspect schema, data types, missing values, and unique counts
3. **KPI Definitions** — Map every business question to a measurable formula before calculation
4. **Data Cleaning** — Document and apply all transformation and validation steps
5. **KPI Calculation** — Compute all core commercial and behavioral metrics
6. **Exploratory Data Analysis** — Event distributions, time trends, top brands/categories/products
7. **Funnel Analysis** — Measure user drop-off at each stage (view → cart → purchase)
8. **Customer Behavior Analysis** — Segment users by action patterns (browsers, abandoners, buyers)
9. **Dashboard Prototype** — Analyst-facing 2×3 matplotlib summary dashboard
10. **Export Analyst Outputs** — Save all results as CSVs to `/outputs`
11. **Final Business Recommendations** — Translate findings into prioritized action items

---

## 📈 Key Findings

### 1. Headline KPIs

| KPI | Value |
|---|---|
| Total Unique Users | 407,283 |
| Total Unique Sessions | 490,398 |
| Total Revenue | $5,125,113.92 |
| Total Purchases | 37,343 |
| Average Order Value (AOV) | $137.24 |
| Overall Conversion Rate | 5.23% |
| View-to-Cart User Rate | 9.08% |
| Cart-to-Purchase User Rate | 57.65% |
| Cart-to-Purchase Event Rate | 69.11% |

---

### 2. Funnel Drop-off Analysis

| Funnel Stage | Unique Users | Conversion from Previous | Drop-off |
|---|---|---|---|
| Product Views | 406,863 | 100.00% | — |
| Cart Additions | 36,952 | 9.08% | 90.92% |
| Purchase Completion | 21,304 | 57.65% | 42.35% |

> ⚠️ **Critical Friction Point:** Over **90.92%** of users browse products but never add a single item to their cart. However, once a user adds an item to their cart, **57.65%** complete a purchase — indicating high purchase intent post-cart.

---

### 3. Customer Segments

| Segment | Users | Share |
|---|---|---|
| View-Only Users (Browsers) | 369,083 | 90.62% |
| Cart Abandoners | 16,896 | 4.15% |
| Single-Purchase Buyers | 13,598 | 3.34% |
| Loyal Multi-Buyers | 7,706 | 1.89% |
| High-Value Users (Top 10%) | 2,131 | 0.52% |

---

### 4. Top Revenue Drivers

**Top 5 Categories by Revenue:**

| Category | Revenue | Purchases |
|---|---|---|
| Computers → Components → Video Cards | $2,604,764.80 | 6,888 |
| Computers → Peripherals → Printers | $364,566.80 | 2,557 |
| Computers → Components → CPUs | $219,168.98 | 1,213 |
| Electronics → Telephones | $150,915.69 | 4,119 |
| Stationery → Cartridges | $103,595.99 | 2,739 |

**Top 5 Brands by Revenue:**

| Brand | Revenue | Purchases |
|---|---|---|
| MSI | $643,492.34 | 1,788 |
| Gigabyte | $556,183.04 | 1,741 |
| Palit | $484,210.58 | 1,077 |
| Asus | $330,147.11 | 1,261 |
| Sapphire | $306,192.94 | 917 |

> ⚠️ **Data Quality Risk:** Missing brand data accounts for **$594,720.15 (11.60%)** and missing category data for **$493,896.91 (9.64%)** of total revenue — ~21% combined unattributed revenue.

---

### 5. Zero-Conversion High-Traffic Products

Products attracting 500+ views with 0 purchases:

| Product ID | Views | Purchases | Purchase Rate |
|---|---|---|---|
| 229036 | 1,150 | 0 | 0.00% |
| 775032 | 1,086 | 0 | 0.00% |
| 83737 | 995 | 0 | 0.00% |
| 1674260 | 946 | 0 | 0.00% |
| 589968 | 891 | 0 | 0.00% |

> 💡 These products have pre-qualified traffic that is failing to convert — likely due to broken checkout, out-of-stock status, uncompetitive pricing, or poor product page quality.

---

## 💡 Business Recommendations

### 1. Resolve Top-of-Funnel Friction (Views → Carts)
- Add trust elements (free shipping badges, warranty indicators) near the "Add to Cart" button.
- Implement live social proof indicators (e.g., "14 users viewed this in the last hour").
- Streamline product image galleries and clarify technical specifications.

### 2. Capture Cart Abandoners via Automated Retargeting
Deploy a three-part cart abandonment email sequence:
- **Email 1 (Hour 1):** Item reminder + customer service angle.
- **Email 2 (Day 1):** Social proof focused on product benefits.
- **Email 3 (Day 3):** Urgency-driven with a one-time 5% discount (24hr validity).

Use social media pixels to retarget abandoners with dynamic ads featuring brands they browsed (MSI, Gigabyte, Palit are highly represented in abandoned carts).

### 3. Audit Zero-Conversion High-Traffic Products
- Build an automated alert that flags any product exceeding 200 views in 30 days with 0% conversion.
- Audit flagged pages for: uncompetitive pricing, incorrect descriptions, out-of-stock status, and rendering errors.

### 4. Fix Data Quality & Catalog Completeness
- Make `brand` and `category_code` mandatory fields in the PIM system before a product can go live.
- Run regular backfills mapping `category_id` values to missing `category_code` and brand names via a lookup dictionary.

---

## 📁 Repository Structure

```
├── .gitignore
├── README.md
├── requirements.txt
├── events.csv
├── notebooks/
│   └── ecommerce_case_study_analysis.ipynb
└── outputs/
    ├── events_cleaned.csv
    ├── kpi_summary.csv
    ├── funnel_summary.csv
    ├── brand_revenue.csv
    ├── category_revenue.csv
    ├── product_purchases.csv
    ├── user_segments.csv
    └── low_conversion_products.csv
```

---

## 💻 How to Run the Analysis

### 1. Prerequisites
Ensure you have **Python 3.9+** installed. Clone or copy the project files into your local directory.

### 2. Set Up Virtual Environment & Dependencies

```bash
# Create virtual environment
python -m venv .venv

# Activate (Windows PowerShell)
.venv\Scripts\Activate.ps1

# Activate (Mac/Linux)
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook notebooks/ecommerce_case_study_analysis.ipynb
```

### 4. Run the Analysis

Run all cells in the notebook. The pipeline will:

1. Ingest `events.csv` from the project root
2. Clean and preprocess the dataset
3. Perform feature engineering (`event_date`, `event_month`, `event_day`, `event_hour`)
4. Calculate all KPIs and funnel metrics
5. Generate visualizations — event distribution, hourly activity, monthly revenue, daily purchases, top brands/categories/products, funnel bar chart, user segments, dashboard prototype
6. Perform customer behavioral segmentation
7. Export 8 analytical CSVs to the `/outputs` folder
