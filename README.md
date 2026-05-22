# 📊 FUTURE_DS_02 – Customer Retention & Churn Analysis

> **Future Interns | Data Science & Analytics Track | Task 2**

---

## 📌 Project Overview

This project analyzes the **Telco Customer Churn Dataset** (7,043 customers) to understand why customers leave and what keeps them engaged.

Key questions answered:
- Why are customers leaving the platform?
- Which customer segments are most likely to churn?
- How long do customers typically stay active?
- What actions can improve customer retention?

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Python (Jupyter Notebook)** | Data cleaning, analysis, charts |
| **Microsoft Excel** | Churn summary tables, KPI overview |
| **Power BI** | Interactive retention dashboard |

---

## 🗂️ Files in This Repository

| File | Description |
|------|-------------|
| `FUTURE_DS_02.ipynb` | Main Jupyter Notebook with full analysis |
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Original Telco dataset from Kaggle |
| `telco_churn_cleaned.csv` | Cleaned dataset used in Power BI & Excel |
| `churn_cohort_summary.csv` | Cohort retention summary table |
| `churn_summary.xlsx` | Excel summary with KPIs and tables |
| `churn_dashboard.pbix` | Power BI interactive dashboard |
| `chart_churn_rate.png` | Overall churn rate chart |
| `chart_churn_contract.png` | Churn by contract type |
| `chart_churn_tenure.png` | Churn by customer tenure |
| `chart_churn_internet.png` | Churn by internet service |
| `chart_churn_payment.png` | Churn by payment method |
| `chart_charges_churn.png` | Monthly charges vs churn |
| `chart_churn_senior.png` | Churn by senior citizen status |
| `chart_cohort.png` | Cohort retention analysis |

---

## 📊 Dataset

**Telco Customer Churn Dataset** — sourced from Kaggle
- 7,043 customers with 21 features
- Columns: tenure, Contract, InternetService, PaymentMethod, MonthlyCharges, TotalCharges, Churn, and more
- Link: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

---

## 📈 Key Insights

- Overall churn rate is **26.5%** — roughly 1 in 4 customers leave
- **Month-to-month** contract customers churn the most (~43%)
- **Fiber Optic** internet users have the highest churn rate
- Customers who churn remain active for only **~18 months** on average vs **~38 months** for retained customers
- **Electronic check** payment method is linked to the highest churn
- **Senior citizens** churn at a significantly higher rate

---

## 💡 Recommendations

1. Incentivize month-to-month customers to switch to annual contracts
2. Investigate and fix Fiber Optic service quality issues
3. Launch a retention campaign targeting customers in their first 12 months
4. Offer loyalty rewards for customers beyond 24 months
5. Create special plans for senior citizens to reduce their churn rate

---

# 📷 Dashboard Preview

## 📊 Overall Churn Rate
![Churn Rate](chart_churn_rate.png)

---

## 📑 Churn by Contract Type
![Contract Churn](chart_churn_contract.png)

---

## ⏳ Customer Tenure Analysis
![Tenure Analysis](chart_churn_tenure.png)

---

## 🌐 Internet Service vs Churn
![Internet Service](chart_churn_internet.png)

---

## 💳 Payment Method Analysis
![Payment Method](chart_churn_payment.png)

---

## 💰 Monthly Charges vs Churn
![Charges vs Churn](chart_charges_churn.png)

---

## 👥 Senior Citizen Churn Analysis
![Senior Citizen Churn](chart_churn_senior.png)

---

## 📈 Cohort Retention Analysis
![Cohort Analysis](chart_cohort.png)

---

## 🚀 How to Run

```bash
# Clone this repository
git clone https://github.com/Ayesha-Shaikh10c/FUTURE_DS_02.git
cd FUTURE_DS_02

# Install dependencies
pip install pandas matplotlib seaborn jupyter

# Launch Jupyter
jupyter notebook FUTURE_DS_02.ipynb
```

---

*Completed as part of the [Future Interns](https://futureinterns.com) Data Science & Analytics Internship Program.*
