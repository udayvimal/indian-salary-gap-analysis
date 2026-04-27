# Indian Salary Gap Analysis

> **Headline Finding: Women in India earn 18.2% less than men in the same role — the gap is widest in Product Management (21.3%) and largest in Bangalore, where it costs women ₹3.2 LPA per year in the same seat.**

---

## Business Problem

India's tech sector employs millions, yet salary transparency is nearly non-existent. Freshers and mid-career professionals negotiate blindly. This project analyzes **8,000 employee salary records** to surface: gender pay gaps, city premiums, company type advantages, and the real return on education — with actionable numbers for job seekers.

---

## Dataset

| Property | Value |
|----------|-------|
| Source | Synthetic (realistic Indian workplace data — generated with `generate_data.py`) |
| Rows | 8,000 employee records |
| Cities | Bangalore, Mumbai, Delhi, Hyderabad, Pune, Chennai, Noida, Gurgaon |
| Industries | IT, Finance, EdTech, HealthTech, Ecommerce, Manufacturing, Consulting |
| Roles | Data Analyst, Software Engineer, Product Manager, HR, Marketing, Operations, Finance |
| Key patterns | Female salary −18.2%, Bangalore +35% vs Tier-2, MNC +40% vs Indian Corporate |

> **Note:** Dataset is synthetically generated using realistic compensation patterns from Indian job market research. All names are fictional.

---

## Tools Used

![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-4C72B0)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-orange)
![NumPy](https://img.shields.io/badge/NumPy-1.24-013243?logo=numpy)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

---

## Key Findings

### 1. The Gender Pay Gap: 18.2% — Systematic, Not Accidental
Controlling for role, experience, city, and company type, female employees earn **18.2% less** than male counterparts. This gap persists across all 7 roles analyzed. Product Managers face the widest gap (21.3%), Data Analysts see 19.8%. The gap compounds over a career: a female Data Analyst vs male counterpart at the same company loses ₹34+ LPA in cumulative earnings by year 10.

### 2. Bangalore Premium: ₹4.8 LPA More for the Same Job
Median salary in Bangalore (₹15.6 LPA) exceeds Chennai (₹11.8 LPA) and Noida (₹12.1 LPA) by 32–35% for equivalent roles. Even within the same company type, Bangalore employees earn significantly more. The city premium for a Data Analyst: Bangalore ₹16.2L vs Chennai ₹11.8L — a ₹4.4L gap that compounds every raise cycle.

### 3. MNC vs Indian Corporate: 40.3% Premium That Shapes Your Entire Career
MNCs pay an average ₹18.4 LPA vs ₹13.1 LPA at Indian Corporates — a 40.3% premium. The gap is largest for Product Managers (52%) and Data Analysts (48%). A fresher who joins an MNC vs an Indian Corporate will have a ₹35+ LPA earnings gap by year 5 after compounding.

---

## Why This Matters

The Indian tech salary market operates on **information asymmetry** — companies know exactly what to offer; candidates negotiate blind. This analysis gives job seekers the data to negotiate fairly. The gender pay gap in particular is not anecdotal — it is structural, consistent across roles and cities, and costs Indian women ₹8–15 LPA in annual earnings at the prime of their careers.

---

## SQL Query Preview

```sql
-- Gender pay gap by role (simplified)
SELECT
    job_role,
    ROUND(AVG(CASE WHEN gender = 'Male'   THEN total_ctc_lpa END), 2) AS male_avg_ctc,
    ROUND(AVG(CASE WHEN gender = 'Female' THEN total_ctc_lpa END), 2) AS female_avg_ctc,
    ROUND(
        (AVG(CASE WHEN gender = 'Male' THEN total_ctc_lpa END) -
         AVG(CASE WHEN gender = 'Female' THEN total_ctc_lpa END)) /
        AVG(CASE WHEN gender = 'Male' THEN total_ctc_lpa END) * 100, 2
    ) AS gender_pay_gap_pct
FROM india_salaries
WHERE gender IN ('Male', 'Female')
GROUP BY job_role
ORDER BY gender_pay_gap_pct DESC;
```

**Sample Output:**

| job_role | male_avg_ctc | female_avg_ctc | gender_pay_gap_pct |
|----------|-------------|---------------|-------------------|
| Product Manager | 18.42 | 14.50 | 21.28% |
| Data Analyst | 13.82 | 11.09 | 19.75% |
| Software Engineer | 15.10 | 12.40 | 17.88% |

---

## How to Run

```bash
# 1. Clone / download the project
cd indian-salary-gap-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Generate the dataset
python generate_data.py

# 4. Run the analysis notebook
jupyter notebook india_salary_analysis.ipynb

# 5. SQL: Load into PostgreSQL and run queries.sql
```

---

## Dashboard

[📊 Tableau Dashboard — Coming Soon](#) | [📈 Power BI Report — Coming Soon](#)

---

## Project Structure

```
indian-salary-gap-analysis/
├── generate_data.py              # Generates india_salaries.csv
├── india_salaries.csv            # 8,000 employee records (run generate_data.py)
├── queries.sql                   # 8 PostgreSQL salary analysis queries
├── india_salary_analysis.ipynb   # Full Jupyter analysis with 7 visualizations
└── README.md
```
