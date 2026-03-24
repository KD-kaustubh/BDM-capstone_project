# 🧺 Optimizing Inventory Management for Enhanced Business Efficiency

**BDM Capstone Project | IIT Madras – BS in Data Science & Applications**
**Student:** Kaustubh Dwivedi | **Roll No:** 23F2004499

---

## 📌 Project Overview

This project is a real-world Business Data Management (BDM) case study conducted for **Shiv Shakti Dry Cleaners**, a local B2C laundry and dry cleaning business in Gomti Nagar, Lucknow (Est. 2015, Annual Turnover ~₹7 Lakhs).

The business faced two critical problems:
- **Inefficient inventory management** leading to wastage and stockouts
- **High customer churn** leading to lost recurring revenue

Using two years of real business data, this project identifies actionable strategies with an estimated **total financial impact of ₹1,44,613**.

---

## 🔍 Key Findings

| Finding | Detail |
|---|---|
| 📉 Customer Churn Rate | **91.4%** of customers classified as Lost or At-Risk |
| 👑 VIP Customers | 26 customers (2.5%) contribute **20% of total revenue** |
| 📈 Peak Season Surge | Q4 (Oct–Dec) revenue **112% higher** than Q3 |
| 🧴 Top Inventory Cost | Laundry Detergent = **23.1%** of total inventory spend |
| ♻️ Wastage Risk | Stain Remover & Bleach have **2+ months** of excess stock |
| 💰 Potential Gain | ₹1,37,242 from retention + ₹7,371 from cost savings |

---

## 📁 Repository Structure

```
bdm-capstone/
│
├── data/
│   ├── INVENTORY_DATASET.xlsx        # Inventory data (Apr 2022 – Mar 2024)
│   └── customer_data.xlsx            # Customer orders (Apr 2023 – Mar 2024)
│
├── notebooks/
│   └── ANALYSIS_MAIN.ipynb           # Full analysis: EDA, RFM, Seasonal trends
│
├── reports/
│   ├── Proposal_Report.pdf           # Project proposal
│   ├── Midterm_Report.pdf            # Midterm findings
│   └── Final_Report.pdf              # Complete analysis & recommendations
│
└── README.md
```

---

## 🛠️ Tools & Technologies

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-Data%20Cleaning-217346?logo=microsoftexcel)

**Analysis Techniques Used:**
- Exploratory Data Analysis (EDA)
- RFM Customer Segmentation (Recency, Frequency, Monetary)
- Seasonal Decomposition & Trend Analysis
- Inventory Wastage Ratio Analysis
- Descriptive Statistics

---

## 📊 Analysis Breakdown

### 1. Inventory & Cost Analysis
- Tracked 8 inventory items across 8 trimesters (Apr 2022 – Mar 2024)
- Identified top cost drivers: Fabric Disinfectant (₹645/unit), Iron Starch Spray (₹540/unit)
- Flagged high-wastage items with stock-to-usage ratio > 2 months

### 2. Seasonal Demand Analysis
- Analysed 2,378 customer orders over 12 months
- Q4 (Oct–Dec) seasonal index = **242** vs Q2 index of only **62**
- Revenue peaked in December 2023 at ₹2,13,208

### 3. Service-Wise Performance
- CL (Dry Cleaning) dominates at **53.1%** of total revenue
- WSI (Wash + Steam Iron) is second at 17.1%
- Opportunity identified for cross-selling CL + SI bundle packages

### 4. RFM Customer Segmentation
- Segmented 1,023 unique customers by Recency, Frequency & Monetary value
- Identified 935 "Lost" customers representing a massive re-engagement opportunity
- Top 10 customers by revenue identified for VIP loyalty program

---

## 💡 Recommendations

| Strategy | Action | Est. Impact |
|---|---|---|
| 🔁 Welcome Back Campaign | 20% discount for 935 lost customers; recover 10% | ₹1,37,240/year |
| 👑 VIP Loyalty Program | 15% off every 5th order for top 26 customers | Retention |
| 📦 Just-in-Time Stocking | 2-month stock cap on low-usage items | ₹7,371/year |
| 📅 Seasonal Pre-stocking | +40% stock buildup in September for Q4 peak | Avoids stockouts |
| 🤝 Supplier Renegotiation | 10–15% reduction on top 5 cost-driver items | Cost savings |

---

## 📂 Dataset Description

### Inventory Dataset
| Column | Description |
|---|---|
| Trimester | Time period (Apr–Jun, Jul–Sep, Oct–Dec, Jan–Mar) |
| Item ID | Unique item identifier |
| Item Name | Name of cleaning supply |
| Left Over Stock | Units remaining at end of trimester |
| Usage Rate (unit/month) | Monthly consumption rate |
| Stock Needed | Required stock based on usage |
| Unit Price (INR) | Cost per unit |
| Total Value of Stock (INR) | Leftover stock × unit price |

### Customer Dataset
| Column | Description |
|---|---|
| Order Date | Date of order placement |
| Customer Name | Customer identifier |
| Primary Services | Service type (CL, WSI, WF, SHC, etc.) |
| Net Amount (INR) | Revenue after discount |
| Pcs. / Weight | Order volume metrics |

---

## 🏢 About the Business

**Shiv Shakti Dry Cleaners**
- 📍 Gomti Nagar, Lucknow, Uttar Pradesh
- 🗓️ Operating since 2015
- 👤 Owner: Mr. Ram Pratap
- 💼 Services: Dry Cleaning (CL), Wash & Steam Iron (WSI), Wash & Fold (WF), Shoe & Hat Cleaning (SHC)
- 📊 Annual Turnover (2023–24): ~₹7 Lakhs

---

## 📜 Academic Context

This project was submitted as the **BDM Capstone Project** for the **BS in Data Science & Applications** degree program offered by the **Indian Institute of Technology, Madras (IIT Madras)**.

> *All recommendations are within the context of the academic project. The institution does not endorse any claims or comments.*

---

## 📬 Connect

**Kaustubh Dwivedi**
- 🎓 IIT Madras BS Data Science | Roll: 23F2004499
- 💼 [LinkedIn](https://www.linkedin.com/in/your-profile) ← *update this*
- 📧 23f2004499@ds.study.iitm.ac.in
