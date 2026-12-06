# Consumer Lending Risk Insights Through Data-Driven Analytics

An end-to-end **Exploratory Data Analysis (EDA)** and **Statistical Hypothesis Testing** project analyzing **307,505** consumer loan applications and historical borrowing records to uncover the primary drivers of loan default and design actionable credit-risk policies.

---

## Business Objective
Consumer finance lenders face a dual risk: approving high-risk applicants increases default losses, while overly strict rules reject creditworthy borrowers. This project evaluates customer demographics, income stability, loan structure, external credit bureau scores, and prior application history to:
* Identify statistically significant behavioral and financial indicators of loan default (`TARGET = 1`).
* Benchmark current portfolio performance against industry standards (`5.00%` target default rate).
* Deliver data-driven underwriting, risk-based pricing, and verification recommendations.

---

## Datasets Used
1. **`credit_risk_applicants.csv`** (`307,511` rows × `122` columns) — Current loan applications containing demographics, income, requested credit, annuity, employment tenure, housing conditions, external bureau scores (`EXT_SOURCE_1/2/3`), and repayment target (`TARGET`).
2. **`credit_risk_previous_loans.csv`** — Historical loan applications linked via `SK_ID_CURR`, used to engineer prior application counts, approval counts, refusal counts (`PREV_REFUSED_COUNT`), and historical refusal rates.
3. **`credit_risk_metadata.csv`** — Data dictionary defining feature semantics and variable types.

*(Note: Raw `.csv` files are excluded from this repository due to GitHub's 100 MB file-size limit; all processed outputs, tables, and visualizations are preserved inside `Consumer_Lending_Risk_EDA.ipynb`.)*

---

## Analytical Workflow
1. **Data Cleaning & Feature Engineering (`Section 2`)**
   * Dropped sparse columns (`>47%` missing) while preserving high-signal predictors (`EXT_SOURCE_1`, `LIVINGAREA_AVG`) and removed 20 redundant `FLAG_DOCUMENT_*` columns.
   * Resolved invalid categorical entries (`XNA` / `Unknown` → `307,505` clean records) and imputed missing occupation/suite values meaningfully.
   * Corrected the `DAYS_EMPLOYED = 365243` sentinel anomaly (`NaN`), converted age and employment tenure to years, capped extreme `AMT_INCOME_TOTAL` outliers at the **99th percentile (`472,500`)**, and median-imputed `<1%` numeric nulls.
   * Engineered domain financial ratios (`CREDIT_INCOME_RATIO`, `ANNUITY_INCOME_RATIO`, `CREDIT_GOODS_RATIO`, `CREDIT_TERM_YEARS`) and aggregated historical loan behavior from `credit_risk_previous_loans.csv` (`307,505 × 64` final dataset).
2. **Exploratory Data Analysis (`Section 3`)**
   * **Univariate Analysis:** Income, credit amount, age, annuity, education level, and employment duration.
   * **Bivariate Analysis:** Default rate comparisons across credit size, income groups/types, housing types, occupation categories, and `EXT_SOURCE_1/2/3`.
   * **Multivariate & Correlation Analysis:** `Income × Credit × Default`, `Age × Occupation × Default`, `Housing Conditions × External Scores`, and numeric correlation heatmaps.
3. **Statistical Hypothesis Testing (`Section 4`, $\alpha = 0.05$)**
   * Formal validation using Welch's two-sample t-tests, one-sample and two-sample proportion Z-tests, and Chi-Square tests of independence.

---

## Key Findings & Hypothesis Test Results ($\alpha = 0.05$)

| # | Hypothesis Question | Statistical Test | Key Metrics / Comparison | Test Statistic & p-value | Decision & Business Takeaway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Is the company's default rate higher than the 5.00% industry benchmark?** | Right-Tailed One-Sample Proportion Z-Test | **Company:** `8.07%` (`24,825 / 307,505`)<br>**Benchmark:** `5.00%` | `Z = 62.5535`<br>`p < 0.0001` | **Reject $H_0$** — Portfolio default rate exceeds the 5.00% benchmark by **+3.07%** (~9,450 excess defaults). |
| **2** | **Do previous loan rejections predict higher current default probability?** | Right-Tailed Two-Proportion Z-Test | **Prior Refusal:** `11.01%` (`10,623 / 96,496`)<br>**No Refusal:** `6.73%` (`14,202 / 211,009`) | `Z = 40.3712`<br>`p < 0.0001` | **Reject $H_0$** — Prior refusals increase default probability by **+4.28 percentage points** (~63.6% higher relative risk). |
| **3** | **Do defaulters have significantly lower external credit scores (`EXT_SOURCE_2`)?** | Left-Tailed Two-Sample Welch's t-test | **Defaulters:** Mean `0.4109` (SD `0.2131`)<br>**Non-Defaulters:** Mean `0.5235` (SD `0.1862`) | `t = -80.52`<br>`p < 0.0001` | **Reject $H_0$** — `EXT_SOURCE_2` provides strong risk separation (`-0.1126` mean gap). |
| **4** | **Are education level and default correlated?** | Chi-Square Test of Independence | `NAME_EDUCATION_TYPE` vs. `TARGET` | Significant ($p < 0.05$) | **Reject $H_0$** — Lower/secondary education tiers default at significantly higher rates than higher education graduates. |
| **5** | **Do demographic & income factors impact default rates?** | Two-Proportion Z-Test / Welch's t-test | Gender (`M` vs. `F`), Income & Stability | Significant ($p < 0.05$) | **Reject $H_0$** — Income stability (`Pensioner` `5.39%` vs. `Working` `9.59%`), younger age (`20–30`), and manual/service roles strongly influence risk. |

---

## Actionable Credit Policy Recommendations
1. **Automated Underwriting Cutoffs:** Flag applicants with **`EXT_SOURCE_2 < 0.40`** and **`PREV_REFUSED_COUNT >= 2`** for senior review or decline, and enforce stricter Credit-to-Income caps on mid-sized loans (`250k–750k`) for borrowers earning under `200k`.
2. **Tiered Customer Profiling:** Fast-track low-risk borrowers (`PREV_REFUSED_COUNT == 0`, `EXT_SOURCE_2 > 0.55`, stable salaried/pensioner profiles) while applying step-up credit limits for moderate-risk applicants.
3. **Risk-Based Interest Pricing:** Link APR bands to composite `EXT_SOURCE` scores and prior refusal history so higher-risk segments are priced for expected loss while low-risk customers receive competitive rates.
4. **Targeted Documentation & Employment Verification:** Require 6 months of bank statements and secondary bureau pulls when `EXT_SOURCE` scores are missing or `PREV_REFUSED_COUNT > 0`, and verify employment tenure (`<1 year`) for high-volatility occupations (`Low-skill Laborers`, `Drivers`).

---

## Tech Stack
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`
* **Environment:** Jupyter Notebook
