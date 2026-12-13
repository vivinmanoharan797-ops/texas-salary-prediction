# 💼 Texas State Employee Salary Prediction

Predicting the annual salary of a Texas state government position from its agency, job title, status, hours and hire year, plus an analysis of salary outliers, manager vs employee pay gaps and hiring trends.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple)

---

## 📌 Overview

The Texas state government wants to understand and estimate payroll for its employees. This project answers four questions in one notebook:

1. **Data analysis:** what does state payroll look like?
2. **Prediction:** can annual salary be predicted for a position?
3. **Outliers:** who are the highest earners?
4. **Pay gap and trends:** where is the gap between managers and employees biggest, and how has pay changed over time?

It also includes a model comparison report and a report on the challenges faced.

## 📂 Dataset

- **Source:** Texas Tribune salary records from the state comptroller ([download link](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/salary.zip))
- **Size:** 149,481 positions across 113 state agencies
- **Key columns:** agency, class title / code, status, hours per week, employ date, hourly rate, monthly and annual pay

## 🔍 Data analysis findings

| Finding | Result |
|---|---|
| Median annual salary | **$44,642** (mean $50,714) |
| Distribution | Right-skewed (skewness 2.7), a few very high earners |
| Duplicate rows | 0 |
| Outliers (IQR rule) | **9,031 employees (6.0%)** above about $91,600 |
| Highest paid roles | Chief scientific, chief investment and executive director positions at agencies such as the Teacher Retirement System and the Cancer Prevention and Research Institute |
| Most common titles | Correctional Officer IV / V / III, Texas Works Advisor II |

The high salaries are real executive and investment roles, so outliers were **kept**, and medians were used for comparisons.

### Manager vs employee wage gap
Managers were identified from job-title keywords (Manager, Director, Chief, Administrator, Commissioner, Supervisor, Head).

- Median manager pay: **$77,879** vs **$44,642** for other positions
- Agencies with the biggest gaps (manager median vs employee median):
  - Cancer Prevention and Research Institute of Texas: about $182,000 vs $67,000
  - Treasury Safekeeping Trust Company: about $173,000 vs $93,000
  - Department of Banking: about $163,000 vs $78,000
  - Teacher Retirement System: about $142,000 vs $69,000

### Changes over time
The data is a single snapshot of current employees, so **hire year** is used to compare groups hired in different years (headcount and median salary by hire year, for top agencies and top job titles).

## 🛠️ Method

```
Load → Clean → EDA → Leakage check → Encode → Train 5 models → Compare → Save best
```

**Data cleaning:** standardised column names, converted `$` and `,` text to numbers, parsed dates, dropped almost-empty columns, kept rows with a valid salary.

**Leakage check:** `monthly` is exactly annual ÷ 12 (correlation 1.0), and `hrly_rate` and `summed_annual_salary` are other forms of the same pay. They were **removed from the inputs**, because otherwise the model would look perfect but be useless for a new position. Names, state number, gender and ethnicity were also excluded, so pay is not predicted from personal attributes.

**Features used:** `agency_name`, `class_code`, `class_title`, `status`, `hrs_per_wk`, `hire_year`

**Encoding:** one-hot for Ridge, ordinal for tree models (with unknown-category handling).

**Split:** 80% train (119,584) and 20% test (29,897).

## 📊 Results

| Model | R² | MAE ($) | RMSE ($) | Train time (s) |
|---|---|---|---|---|
| **Ridge Regression** | **0.926** | 3,359 | **6,910** | 0.9 |
| Extra Trees | 0.901 | 3,089 | 7,974 | 11.3 |
| Random Forest | 0.875 | 3,041 | 8,975 | 17.8 |
| Decision Tree | 0.865 | 3,233 | 9,305 | 0.5 |
| Gradient Boosting | 0.862 | 4,015 | 9,399 | 3.6 |

**Recommended model: Ridge Regression.** It has the best R² and RMSE, which means fewer large mistakes on high salaries, and it trains in under a second. Random Forest and Extra Trees have a slightly lower average error (MAE), so they do better on typical salaries but worse on the extreme ones.

**Example prediction:** a Clerk I at the Texas Department of Criminal Justice (full time, 40 hours, hired 2019) was predicted at $22,442 against an actual $22,275.

## 🧗 Challenges faced

| Challenge | Technique | Reason |
|---|---|---|
| Target leakage (monthly, hourly rate) | Removed from features | Prevents a fake-perfect model |
| Salaries stored as text with `$` and `,` | Cleaned text, `to_numeric(errors="coerce")` | Bad values become NaN instead of crashing |
| Mixed-type and almost-empty columns | Dropped them | No information, caused load warnings |
| High-cardinality categories (about 1,400 job titles) | One-hot for Ridge, ordinal for trees | Fast and handles unseen titles |
| Right-skewed salaries with high earners | IQR rule, kept outliers, used medians | Outliers are real roles, not errors |
| Snapshot data with no pay history | Hire year as a proxy for time | Trends are by hiring cohort |
| Sensitive attributes | Excluded gender and ethnicity from inputs | Avoids biased predictions |

## ⚠️ Limitations

- The model uses one train/test split and fixed hyperparameters (no cross-validation or tuning).
- Trends are by hire year, not true salary history.
- Manager is detected from title keywords, so some titles may be misclassified.
- Retrain regularly with new payroll data and monitor the error.

## 🚀 How to run

```bash
git clone https://github.com/vivinmanoharan797-ops/texas-salary-prediction.git
cd texas-salary-prediction
pip install -r requirements.txt
jupyter notebook PRCP_1024_Texas_Salary_Prediction_Fixed.ipynb
```

Download `salary.zip` from the dataset link, extract the CSV, and update the file path in the "Load the data" cell (the notebook currently reads `/content/salary[1].csv`, a Google Colab path).

## 📁 Project structure

```
texas-salary-prediction/
├── PRCP_1024_Texas_Salary_Prediction_Fixed.ipynb
├── README.md
└── requirements.txt
```

## 🧰 Tech stack

Python · Pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Joblib

## 👤 Author

**Vivin**
GitHub: [@vivinmanoharan797-ops](https://github.com/vivinmanoharan797-ops)
