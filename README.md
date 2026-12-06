# 💳 Consumer Lending Risk Insights Through Data-Driven Analytics

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Data%20Analysis-Pandas%20%7C%20NumPy-150458?logo=pandas&logoColor=white)
![Statistics](https://img.shields.io/badge/Hypothesis%20Testing-SciPy%20%7C%20Statsmodels-green)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white)

> **Can historical borrowing behavior and external bureau signals predict who will default before a single rupee is disbursed?**  
> An end-to-end **Exploratory Data Analysis (EDA)** and **Statistical Hypothesis Testing** investigation across **307,505 consumer loan applications** and historical credit records—built to help credit risk teams cut bad-loan losses without turning away creditworthy borrowers.

---

## 📊 Executive Snapshot: Portfolio at a Glance

| Metric | Portfolio Finding | Risk & Business Implication |
| :--- | :--- | :--- |
| **Applications Analyzed** | **307,505** clean records (`64` engineered features) | Merged current applications with aggregated prior loan histories |
| **Portfolio Default Rate** | **8.07%** (`24,825` defaults) | Exceeds the **5.00%** industry benchmark by **+3.07%** (~9,450 excess defaults) |
| **Prior Refusal Penalty** | **11.01%** vs. **6.73%** default rate | Applicants with past loan rejections carry **~64% higher relative risk** |
| **Top Predictive Signal** | `EXT_SOURCE_1 / 2 / 3` (`r = -0.155` to `-0.179`) | Defaulters score **0.11 points lower** on average (`0.411` vs. `0.524`) |
| **Highest-Risk Segment** | Young (`20–30`) manual/service earners (`<200k` income) | Low-skill laborers hit **17.16%** default; renters hit **12.31%** |

---

## 🎯 The Business Challenge
Consumer finance lenders walk a tightrope between two costly mistakes:
1. **Approving High-Risk Applicants** → Direct principal write-offs and rising portfolio default exposure.
2. **Rejecting Creditworthy Borrowers** → Lost interest revenue and customer churn.

Acting as a **Credit Risk Data Analyst**, this project translates raw customer demographics, loan structures, housing conditions, external credit bureau scores, and prior application histories into **statistically validated underwriting rules**.

---

## 🗂️ Data Architecture & Engineering Pipeline
1. **`credit_risk_applicants.csv`** (`307,511 × 122`) — Applicant demographics, income, requested credit, annuity, occupation, housing metrics, external bureau scores (`EXT_SOURCE_1/2/3`), and repayment outcome (`TARGET`).
2. **`credit_risk_previous_loans.csv`** — Historical loan applications aggregated per customer (`SK_ID_CURR`) to capture repeat borrowing and rejection patterns.
3. **`credit_risk_metadata.csv`** — Feature definitions and domain context.

### 🔧 Key Data Cleaning & Feature Engineering Highlights
* **Smart Missing-Value Filtering:** Dropped features with `>47%` missingness while retaining `EXT_SOURCE_1` and `LIVINGAREA_AVG` for high-signal risk modeling, and stripped 20 low-utility `FLAG_DOCUMENT_*` columns.
* **Anomaly & Outlier Remediation:** Fixed the `DAYS_EMPLOYED = 365243` (~1,000-year pensioner/unemployed sentinel) anomaly (`NaN`), converted negative day counters into `AGE_YEARS` and `EMPLOYMENT_YEARS`, and capped extreme income outliers at the **99th percentile (`472,500`)**.
* **Domain Ratio Engineering:** Built repayment-stress indicators (`CREDIT_INCOME_RATIO`, `ANNUITY_INCOME_RATIO`, `CREDIT_GOODS_RATIO`, `CREDIT_TERM_YEARS`) plus behavioral history features (`PREV_APP_COUNT`, `PREV_APPROVED_COUNT`, `PREV_REFUSED_COUNT`, `PREV_REFUSAL_RATE`).

*(Note: Raw `.csv` datasets exceed GitHub's 100 MB limit and are excluded; all outputs, tables, and charts are preserved inside [`Consumer_Lending_Risk_EDA.ipynb`](Consumer_Lending_Risk_EDA.ipynb).)*

---

## 🔍 Top Discovery Highlights from EDA
* **💰 Income Stability Beats Raw Income:** Salaried `Working` applicants under `200k` default at **~10.0%**, whereas `Pensioners` (**5.39%**) and `State servants` (**5.75%**) remain low-risk across every income bracket.
* **📦 Loan Size Isn't the Culprit—Proportionality Is:** Defaulters actually take *smaller* median loans (`497,520` vs. `517,788`). Default risk spikes when lower/mid-income borrowers take mid-sized loans (`250k–750k`) with high debt-to-income ratios.
* **👷 Age × Occupation Compounding Risk:** Younger borrowers (`20–30`) in manual and service roles face the steepest default rates—led by **Low-skill Laborers (`17.16%`)** and **Young Drivers (`14.52%`)**—while `Accountants` (`4.83%`) and `Managers` (`6.21%`) stay well below average.
* **🏠 Housing Stability Matters:** Borrowers in `Rented apartments` (**12.31%**) and living `With parents` (**11.70%**) default at **1.5×** the portfolio average (`8.07%`).

---

## 🧪 Statistical Hypothesis Testing ($\alpha = 0.05$)

| # | Business Question | Statistical Test | Evidence & Metrics | Statistic & p-value | Verdict & Business Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Is the portfolio default rate above the 5.00% industry benchmark?** | Right-Tailed One-Sample Proportion Z-Test | **Portfolio:** `8.07%` (`24,825 / 307,505`)<br>**Benchmark:** `5.00%` | `Z = 62.5535`<br>`p < 0.0001` | **Reject $H_0$** — Tighten risk cutoffs to eliminate ~9,450 excess defaults. |
| **2** | **Do prior loan rejections predict higher default risk?** | Right-Tailed Two-Proportion Z-Test | **Prior Refusal:** `11.01%`<br>**No Refusal:** `6.73%` | `Z = 40.3712`<br>`p < 0.0001` | **Reject $H_0$** — Use `PREV_REFUSED_COUNT` as a primary behavioral red flag. |
| **3** | **Do defaulters have lower external bureau scores (`EXT_SOURCE_2`)?** | Left-Tailed Two-Sample Welch's t-test | **Defaulters:** `0.4109` (SD `0.2131`)<br>**Non-Defaulters:** `0.5235` (SD `0.1862`) | `t = -80.52`<br>`p < 0.0001` | **Reject $H_0$** — Anchor credit scorecards around composite `EXT_SOURCE` tiers. |
| **4** | **Are education level and default correlated?** | Chi-Square Test of Independence | `NAME_EDUCATION_TYPE` vs. `TARGET` | Significant ($p < 0.05$) | **Reject $H_0$** — Apply stricter affordability checks on lower/secondary tiers. |
| **5** | **Do income & gender significantly affect default rates?** | Welch's t-test / Two-Proportion Z-Test | Income & Gender (`M` vs. `F`) segments | Significant ($p < 0.05$) | **Reject $H_0$** — Pair income verification with employment type rather than income alone. |

---

## 🚀 Actionable Credit Policy Roadmap
1. **Automated Underwriting Guardrails:** Trigger mandatory senior review or decline when **`EXT_SOURCE_2 < 0.40`** AND **`PREV_REFUSED_COUNT >= 2`**, and cap `CREDIT_INCOME_RATIO` on `250k–750k` loans for earners under `200k`.
2. **Three-Tier Borrower Segmentation:**
   * **Tier A (Fast-Track):** Zero prior refusals, `EXT_SOURCE_2 > 0.55`, stable salaried/pensioner profile → Instant approval & higher limits.
   * **Tier B (Step-Up):** Single prior refusal or mid-range bureau score (`0.40–0.55`) → Reduced initial ticket size with limit upgrades after 6 on-time payments.
   * **Tier C (High Scrutiny):** Multiple refusals (`11.01%` default segment) or `EXT_SOURCE_2 < 0.40` → Manual underwriting & stricter caps.
3. **Risk-Based APR Pricing:** Replace flat interest rates with tiered APR bands tied to `EXT_SOURCE` composite scores and prior refusal history.
4. **Targeted Verification:** Require 6 months of bank statements, secondary bureau pulls, and employment tenure checks (`<1 year`) only for Tier B/C or thin-file (`EXT_SOURCE` missing) applicants—keeping onboarding frictionless for safe borrowers.

---

## 🛠️ Tech Stack & Repository Contents
* **Core Stack:** `Python 3` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `SciPy` · `Statsmodels` · `Jupyter Notebook`
* **Deliverables:**
  * [`Consumer_Lending_Risk_EDA.ipynb`](Consumer_Lending_Risk_EDA.ipynb) — Full cleaning pipeline, univariate/bivariate/multivariate EDA, correlation analysis, hypothesis tests, and credit strategy.
  * `Problem Statement.docx` — Case study objectives and analytical specifications.
  
