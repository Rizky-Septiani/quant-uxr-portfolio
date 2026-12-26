# 📊 Quantitative UX Research & Behavioral Data Science Portfolio

*Bridging Deep Behavioral Science, Psychometric Integrity, and Advanced SQL/Python Analytics to Drive Product Strategy.*

---

## 👋 About Me
I am a Licensed Clinical Psychologist who has successfully transitioned into Quantitative UX Research & Behavioral Data Science. My professional background spans academic, technical, and clinical domains—giving me a unique edge in understanding complex human behaviors, unconscious user processes, and emotional friction points. By marrying psychological rigor with advanced statistical computing in Python and SQL, I translate messy behavioral data into airtight, bulletproof business insights and feature prioritization models that executive leaders can confidently act upon.

**Core Competencies:** Python (`pandas`, `numpy`, `statsmodels`, `scipy.stats`, `scikit-learn`, `matplotlib`, `seaborn`) | Experimental Design & Governance (A/B Testing, Power & MDE Sizing, SRM Auditing, Guardrail Monitoring, Sequential Testing, $2 \times 2$ Factorial MVT) | Statistical & Bayesian Inference (Frequentist Z/Chi-Square, OLS Regression, ANOVA, Beta-Binomial Bayesian Modeling, Multiple-Testing Control, Bootstrap & Monte Carlo) | Psychometrics & UX Measurement (Likert Scaling, SUS, HEART, EFA, Cohort Heterogeneity) | SQL & BI Analytics (CTEs, Window Functions, Funnel & Cohort Analysis, Google Looker Studio) | Data Communication & Product Strategy.

---

## 📁 Key Projects

### 01 · KreditKu FinTech App: Predictive User Satisfaction & Feature Prioritization
`Python` `OLS Multiple Regression` `Statistical Diagnostic Testing` `Data Visualization`

An end-to-end quantitative UX evaluation of the KreditKu micro-lending mobile application ($N = 200$ respondents):
* **Descriptive Profiling:** Segmented and cross-analyzed core behaviors between new and existing users.
* **Statistical Diagnostics:** Audited regression assumptions including Multicollinearity (VIF checks) and Residual Normality to ensure maximum data integrity.
* **Predictive Modeling:** Built a Multiple Linear Regression (OLS) framework to isolate the true mathematical drivers of overall user satisfaction.
* **Key Finding:** Information clarity (`clarity_score`) emerged as the single most powerful driver of user satisfaction ($\beta = +0.321, p < 0.001$), completely outperforming physical system efficiency metrics. The final optimized model successfully accounts for **54.7% (Adjusted R-Squared)** of the total variance in user satisfaction.
* **Strategic Recommendation:** Prioritize immediate UX simplification of terms and credit transparency over micro-level page optimization to maximize user retention.

➔ [View Full Python Notebook & Diagnostics](./01_predictive_regression/)

---

### 02. Advanced UX Metrics & Psychometric Validation Pipeline
**Ecosystem:** TanamSaham + InvestPintar | **Tools:** `Python` `Psychometrics` `Factor Analysis (EFA)` `Survey Weighting`

* **Methodological Rigor:** Validated an 8-item user trust scale using Classical Test Theory (**Cronbach’s Alpha**, Item-Total Correlation) and **Exploratory Factor Analysis (EFA)** with Varimax rotation to expose latent user dimensions.
* **Bias Mitigation & Inferential Analytics:** Applied **post-stratification survey weighting** across 500+ respondents to correct sampling bias, combined with **Bootstrap Resampling (1,000 iterations)** for NPS confidence intervals ($95\%$ CI) and **Chi-Square/Cramer’s V** tests.
* **Executive Impact:** Delivered standard metrics (NPS, CSAT, CES, SUS) mapped against global benchmarks, item-level usability diagnostics, and a C-suite ready 2x2 Feature Priority Matrix.

➔ [View Full Stage 2 Diagnostics & Notebook](./02_advanced_metrics/)

---

### 03 · GajiKu Q1 2024: End-to-End Behavioral Analytics & Growth Report

Tools: SQL (SQLite) | Python (Pandas, Matplotlib) | Looker Studio Pipeline

Behavioral Diagnostics: Constructed multi-step transactional conversion funnels, D1/D7/D30 cohort retention matrices, and session exit event taxonomy (isolating `help_open` as a major dead-end friction point).

Advanced SQL Engineering: Developed ANSI SQL window function trendlines (`LAG()`, 30-day moving averages, cumulative revenue aggregation) and designed an enterprise-grade multi-layer CTE composite User Health Scoring engine (0–100 scale).

Executive Impact & Data Pipeline: Uncovered a 55% drop-off rate between app open and transfer initiation, validated higher long-term retention among Premium subscribers, and built automated CSV data pipelines for executive Looker Studio dashboarding.

➔ [View Full Stage 3 SQL Analytics Notebook & BI Pipeline](./03_behavioral_sql)

---

### 04. End-to-End A/B Testing & Behavioral Experimentation Pipeline
**Ecosystem:** GajiKu Fintech (`EXP-2024-047`) | **Tools:** `Python` `Frequentist & Bayesian Inference` `SRM & Guardrail Auditing` `Factorial MVT`

* **Methodological Rigor:** Evaluated a Blue-to-Green CTA redesign across $N = 16,000$ randomized users ($31.575\%$ vs. $33.350\%$; $+1.775\%$ absolute / $+5.62\%$ relative lift, $z = 2.40$, $p = 0.0083$, $95\%$ CI $[+0.32\%, +3.23\%]$, Cohen's $h = 0.038$), paired with **Bayesian Beta-Binomial modeling** ($P(\text{Treatment} > \text{Control}) = 99.2\%$), **Sample Ratio Mismatch (SRM)** checks, multiple-testing corrections, and $2 \times 2$ factorial MVT.
* **Guardrail & Cohort Diagnostics:** Verified zero system degradation across session duration ($+6.2\text{s}$, $p < 0.0001$) and error rate ($3.11\%$ vs. $3.26\%$, $p = 0.2946$), with consistent positive lift across Android ($+3.3\%$), iOS ($+2.0\%$), returning users ($+2.0\%$), and new users ($+4.0\%$).
* **Executive Impact:** Recommended **100% production rollout** (~295 incremental transfers/day, ~IDR 46B/month transaction volume, ~IDR 1B/month monetized uplift) alongside automated error-rate rollback triggers and follow-up CTA micro-interaction MVT.

➔ [View Full Stage 4 Diagnostics & Notebook](./04_ab_testing/)

---

## 🛠️ Data Science & UX Research Tech Stack

| Category | Tools & Libraries |
| :--- | :--- |
| **Programming Languages** | Python, SQL (SQLite, ANSI SQL, PostgreSQL / BigQuery) |
| **Data Manipulation & Resampling** | `pandas`, `numpy`, Bootstrap Resampling, Monte Carlo Simulation |
| **Statistical Computations & Inference** | `statsmodels`, `scipy.stats`, `scikit-learn`, Frequentist Z/Chi-Square Tests, Beta-Binomial Bayesian Inference, Cohen's $h$ |
| **Experimentation & Governance** | Power & MDE Sizing, Sample Ratio Mismatch (SRM) Auditing, Guardrail Monitoring, Sequential Testing (Lan–DeMets Alpha Spending), Multiple-Testing Corrections (FWER/FDR, Bonferroni, Benjamini–Hochberg), $2 \times 2$ Factorial MVT |
| **Data Visualization & BI** | `matplotlib`, `seaborn` (Executive Dashboards & Diagnostic Decks), Google Looker Studio |
| **Advanced SQL Analytics** | Window Functions (`LAG()`, Moving Averages, Running Totals), Multi-Layer CTEs, Funnel & Cohort Segmentation |
| **UX & Psychometric Metrics** | Likert Scaling, System Usability Scale (SUS), HEART Framework, Exploratory Factor Analysis (EFA), Subgroup Heterogeneity Testing |
| **Environments** | Google Colab, Jupyter Notebooks, GitHub |

---
## 🚀 How to Run the Pipeline

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/Rizky-Septiani/quant-uxr-portfolio.git](https://github.com/Rizky-Septiani/quant-uxr-portfolio.git)
   cd quant-uxr-portfolio
2. Environment Setup & Dependencies:
Ensure Python 3.10+ is installed along with the required libraries:
pip install numpy pandas matplotlib seaborn scipy factor_analyzer
3. **Execute the Notebooks & SQL Scripts:** Open and run all cells in Stages 1–4 using Jupyter Notebook or Google Colab. For Stage 3 SQL deliverables (if stored as standalone `.sql` files alongside notebook queries), inspect or execute them in a SQL client (e.g., DB Browser for SQLite, DBeaver, or BigQuery/PostgreSQL console) or via Python `sqlite3` / `pandas` inside the notebook.


*This portfolio serves as a live testament to continuous learning and empirical rigor. Updated regularly.*  
*Open for global opportunities, technical collaborations, and research discussions.*

---

## 👤 Author & Contact
- **Rizky Septiani** — Quantitative UX Researcher | Behavioral Data Scientist | Product Analytics Specialist
- 📧 **Email:** [rizky.septiani91@gmail.com]
- 💼 **LinkedIn**: [Rizky Septiani](https://www.linkedin.com/in/rizky-septiani-psy)
- 🌐 **GitHub**: [@Rizky-Septiani](https://github.com/Rizky-Septiani)
