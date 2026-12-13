# Bank Customer Churn Analysis — Power BI & Python EDA

![Cybex IT Group Internship](https://img.shields.io/badge/Cybex_IT_Group-Data_Analyst_Internship-0A66C2?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-Pandas_%7C_Matplotlib_%7C_Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Privacy](https://img.shields.io/badge/Data_Privacy-No_Raw_Data_Published-2EA44F?style=for-the-badge)

> **Internship Project Highlight:** Built during my **Data Analyst Internship at Cybex IT Group**, combining Python exploratory data analysis with an executive Power BI reporting layer to uncover customer attrition drivers and retention opportunities.

<!-- Uncomment once exported into assets/: ![Bank Customer Churn Overview Dashboard](assets/01_churn_overview.png) -->

---

## 1. Business Problem

Retail banks lose substantial recurring revenue and deposit volume when existing customers quietly close accounts. Using **10,000 customer banking records**, this project answers three executive questions:
1. What is the overall churn baseline, and which **demographic segments** (age, geography, gender) carry the highest risk?
2. How do **account balances, product holdings, and activity status** affect retention?
3. Which **behavioral warning signs** (such as customer complaints) require immediate operational intervention?

---

## 2. Executive KPI Highlights

| Metric | Value | Business Context |
| :--- | :---: | :--- |
| **Customer Records Analyzed** | **10,000** | 0 missing values, 0 duplicates after audit |
| **Overall Churn Rate** | **20.38%** | 2,038 exited vs. 7,962 retained (~1 in 5) |
| **Complainant Churn Rate** | **99.51%** | 2,034 of 2,044 complainants exited (`r = 0.996`) |
| **Highest-Risk Age Band** | **56.04%** | Customers aged 50–59 (vs. 7.56% for 18–29) |
| **Highest-Risk Market** | **32.44%** | Germany (2x higher than France at 16.17%) |
| **Optimal Product Holding** | **7.60%** | Lowest churn among 2-product customers |

---

## 3. Power BI Dashboard & Notebooks

> [!NOTE]
> **Dashboard Status:** The 2-page Power BI report (*Churn Overview* and *Customer Risk & Segmentation*) is currently being polished. Visual exports (PNG screenshots and `dashboard_preview.pdf`) will be added to `assets/` in the next update—while the full Python cleaning and EDA notebooks below are complete and viewable now.

<!-- Uncomment once exported into assets/:
| Churn Overview | Customer Risk & Segmentation |
| :---: | :---: |
| ![Churn Overview](assets/01_churn_overview.png) | ![Customer Risk Segmentation](assets/02_customer_risk_segmentation.png) |

- 📄 **[View Full Multi-Page Dashboard (PDF)](assets/dashboard_preview.pdf)**
-->

- 📓 **[01 — Data Cleaning & Preparation Notebook](notebooks/01_data_cleaning_and_prep.ipynb)**
- 📊 **[02 — Exploratory Data Analysis Notebook](notebooks/02_exploratory_data_analysis.ipynb)**

> **Data Privacy Notice:** Raw/processed `.csv` datasets and `.pbix` files (which embed raw data inside their data model) are intentionally excluded from this public repository via `.gitignore`. All insights are verified through high-resolution dashboard exports and fully executed Python notebooks without exposing any customer PII.

---

## 4. Dataset Schema Overview

- **Raw Volume:** `10,000` rows × `18` columns (reduced to `15` analytical features after dropping `RowNumber`, `CustomerId`, and `Surname` for privacy and modeling hygiene).

| Feature Group | Columns | Description |
| :--- | :--- | :--- |
| **Target** | `Exited` | Customer churn flag (`1` = Churned, `0` = Retained) |
| **Demographics** | `Geography`, `Gender`, `Age` | Country (`France`, `Germany`, `Spain`), gender, customer age |
| **Financial Profile** | `CreditScore`, `Balance`, `EstimatedSalary` | Credit score (`350–850`), account balance, estimated salary |
| **Product & Engagement** | `Tenure`, `NumOfProducts`, `HasCrCard`, `IsActiveMember`, `Card Type`, `Point Earned` | Years with bank, product count (`1–4`), card tier, loyalty points |
| **Service & Feedback** | `Complain`, `Satisfaction Score` | Complaint indicator (`0/1`) and satisfaction rating (`1–5`) |

---

## 5. Key Insights (Verified from EDA)

1. **Unresolved Complaints Virtually Guarantee Attrition:** **99.51%** (`2,034 / 2,044`) of customers who filed a complaint exited, compared to just **0.05%** (`4 / 7,956`) of non-complainants. *(Note: For predictive modeling, `Complain` has `r = 0.996` with `Exited` and should be audited for temporal target leakage.)*
2. **Middle-Aged & German Segments Drive Disproportionate Loss:** Churn surges to **56.04%** for ages **50–59** and **30.83%** for ages **40–49**. Regionally, **Germany (32.44%)** loses customers at roughly twice the rate of **Spain (16.67%)** and **France (16.17%)**.
3. **2-Product Customers Are the Loyalty Sweet Spot:** Customers holding **2 products** churn at only **7.60%**, compared to **27.71%** for 1-product holders, **82.71%** for 3-product holders, and **100%** (`60 / 60`) for 4-product holders.
4. **High-Balance & Inactive Customers Pose Deposit Risk:** Positive-balance customers churn at **24.10%** (mean churned balance `$91,109` vs. `$72,743` retained) compared to **13.82%** for zero-balance accounts. Inactive members churn nearly twice as often (**26.87%**) as active members (**14.27%**).

---

## 6. Business Recommendations

1. **Establish a 48-Hour Complaint Recovery SLA:** Route every logged complaint immediately to a specialized retention desk empowered with fee waivers and rapid issue resolution.
2. **Target Germany & Ages 40–59 with Proactive Retention:** Conduct root-cause service audits in Germany and deploy relationship check-ins for high-balance customers aged 40–59 before churn triggers occur.
3. **Encourage Cross-Sell to 2 Products & Digital Activation:** Nudge inactive and single-product customers toward a complementary second product and digital banking engagement, while auditing why 3–4 product bundles experience extreme attrition.

---

## 7. Repository Structure & Local Reproduction

```text
bank-customer-churn-analysis/
├── README.md
├── requirements.txt
├── .gitignore                         # Excludes data/, *.csv, *.xlsx, *.pbix
├── assets/
│   ├── 01_churn_overview.png
│   ├── 02_customer_risk_segmentation.png
│   ├── dashboard_preview.pdf
│   └── README.md
└── notebooks/
    ├── 01_data_cleaning_and_prep.ipynb
    └── 02_exploratory_data_analysis.ipynb
```

To run the notebooks locally with your own copy of the dataset:
```bash
pip install -r requirements.txt
# Place Bank-Customer-Attrition-Insights-Data.csv in data/raw/
jupyter notebook notebooks/
```
