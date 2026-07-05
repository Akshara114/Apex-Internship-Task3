# Task 3 — Deep-Dive Analysis & Interactive Dashboarding
**ApexPlanet Data Analytics Internship | Dataset: `ApexPlanet_DataAnalytics_Dataset.xlsx`**

---

## 1. Dataset Overview

| Field | Detail |
|---|---|
| Rows | 1,000 orders (992 unique after de-duplication) |
| Customers | 947 unique customers |
| Date Range | Jan 1, 2025 – Jan 1, 2026 |
| Categories | Electronics, Education, Grocery, Furniture, Fashion |
| Cities | Bengaluru, Kolkata, Hyderabad, Patna, Mumbai, Delhi, Gaya, Pune |
| Columns | Order_ID, Order_Date, Customer_ID, Customer_Name, Age, Gender, City, Product, Category, Quantity, Unit_Price, Total_Sales |

**Cleaning steps:** filled missing `Age` (20 rows) with the median age; filled missing `City` (13 rows) as `Unknown`; verified `Total_Sales = Quantity × Unit_Price` for consistency; parsed `Order_Date` to datetime.

---

## 2. Core KPIs

KPIs were chosen to fit what this dataset actually supports: a single-snapshot retail transaction log with mostly one order per customer, rather than a subscription/session-based product. That ruled out classic SaaS metrics like conversion funnels or MRR churn, in favor of retail-appropriate KPIs.

| # | KPI | Formula | Business Rationale | Value |
|---|---|---|---|---|
| 1 | **Total Revenue** | `Σ Total_Sales` | Top-line health check across the business | ₹13.94 Cr |
| 2 | **Average Order Value (AOV)** | `Total Revenue / Number of Orders` | Tracks basket size; a lever for upsell/bundling strategy | ₹1,40,524 |
| 3 | **Average Customer Lifetime Value (CLV)** | `Σ Total_Sales per Customer, averaged across customers` | Shows how much a typical customer is worth — guides acquisition spend | ₹1,47,201 |
| 4 | **Repeat Purchase Rate** | `(Customers with ≥2 orders) / (Total Customers) × 100` | Direct proxy for loyalty/retention; low values signal a churn/re-engagement problem | 5.49% |
| 5 | **Category Revenue Contribution** | `Category Revenue / Total Revenue × 100` | Identifies which product lines drive the business, informing inventory & marketing priority | Electronics 36.4%, Education 18.0%, Grocery 15.9%, Furniture 15.4%, Fashion 14.2% |

**Key read:** Repeat Purchase Rate of 5.49% is the single biggest red flag in this KPI set — the business is running almost entirely on one-time transactions, which is the direct motivation for the segmentation deep-dive below.

---

## 3. Deep-Dive: Customer Segmentation Analysis

### Why segmentation (and not cohort or funnel analysis)
- **Cohort/retention analysis** needs repeat behavior over time; with 895 of 947 customers making exactly one purchase, month-over-month retention curves would be built on almost no signal.
- **Funnel analysis** needs step-by-step behavioral/session data (views → cart → checkout), which this transactional dataset doesn't capture.
- **Segmentation** works well here because every customer has usable Monetary, Recency, Frequency, and Category signal from a single order — enough to group customers into actionable buckets.

### Method
An RFM-lite feature set was built per customer:
- **Monetary** – total spend
- **Recency** – days since last order (relative to the latest date in the data)
- **Average Order Value** – spend per order
- **Frequency** – number of orders

Features were standardized and clustered with **K-Means (k=4)**. Cluster count was chosen because it consistently produced the clearest separation between high-recency/high-spend and low-recency/low-spend groups without over-fragmenting the base.

### Resulting Segments

| Segment | Customers | Total Revenue | Avg Order Value | Avg Age | Profile |
|---|---|---|---|---|---|
| **Loyal High-Value** | 52 (5.5%) | ₹1.62 Cr | ₹1,54,135 | 41.5 | The only meaningfully repeat-buying group (avg. 2 orders); most recent activity of the high-spend segments. Strongest Electronics + Education skew. |
| **High-Value One-Time** | 221 (23.3%) | ₹6.66 Cr | ₹3,01,565 | 41.6 | Biggest single-order spenders (often Laptop/Mobile purchases) but haven't returned in ~6 months on average. Drives **48% of total revenue** despite being under a quarter of customers. |
| **Low-Value Recent** | 331 (35.0%) | ₹2.72 Cr | ₹82,187 | 41.3 | Bought recently (~3 months ago) but small basket size — early-stage customers worth nurturing. |
| **Low-Value Dormant** | 343 (36.2%) | ₹2.94 Cr | ₹85,643 | 41.2 | Long time since last order (~9 months) and low spend — lowest priority / natural churn. |

*(Age and gender were not strong differentiators between segments — the split is driven almost entirely by spend and recency, not demographics.)*

### Business Implications
1. **Revenue is concentrated in "High-Value One-Time" buyers (48% of revenue, 23% of customers)** who haven't come back. A targeted win-back campaign (e.g., extended warranty offers, accessory bundles for their Electronics purchase) is the highest-leverage action available.
2. **"Loyal High-Value" customers are rare (5.5%) but prove repeat behavior is possible** — worth studying what differentiates them (likely Electronics + Education combo buyers) to replicate via loyalty programs.
3. **"Low-Value Dormant" (36% of the base) is the largest segment but lowest priority** — reactivation campaigns here should be low-cost (email/SMS) rather than high-touch.
4. Electronics dominates every segment's top category, confirming it as the core acquisition driver — but its low repeat rate suggests it's a durable-goods category (long replacement cycle), which is *expected* and should temper repeat-rate expectations for that category specifically.

---

## 4. Interactive Dashboard

An interactive HTML/Chart.js dashboard (`dashboard.html`) was built covering:
- **KPI header** — the 5 core KPIs above
- **Monthly revenue trend**
- **Revenue by Category** and **Revenue by City**
- **Segment cards** with size, revenue, AOV, and a recommended action per segment
- **Segment × Category affinity** chart showing what each segment tends to buy

See the linked live dashboard for the interactive version.

---

## 5. Files in this Deliverable
- `Deep_Dive_Report.md` — this report
- `dashboard.html` — interactive dashboard (open in any browser)
- `customer_segments.csv` — customer-level data with assigned segment, for further analysis
- `cleaned_sales.csv` — cleaned transaction-level dataset
