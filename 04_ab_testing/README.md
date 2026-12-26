# 🧪 GajiKu CTA Optimization (`EXP-2024-047`)

An end-to-end A/B testing experimentation report evaluating a CTA button color redesign (**Blue → Green**) in the **GajiKu** transfer initiation flow.

## 📊 Experiment Summary

| Metric / Parameter | Result |
| :--- | :--- |
| **Sample Size** | $N = 16,000$ randomized users ($8,000$ Control / $8,000$ Treatment) |
| **Target MDE** | $+1.50\%$ absolute ($\alpha = 0.05$, $80\%$ power) |
| **Primary Conversion** | **31.575%** (Control) vs. **33.350%** (Treatment) |
| **Lift** | **+1.775%** absolute / **+5.62%** relative ($z = 2.40$, $p = 0.0083$, 95% CI $[+0.32\%, +3.23\%]$) |
| **Effect Size** | Cohen's $h = 0.038$ |
| **Bayesian Posterior** | $P(\text{Treatment} > \text{Control}) = \mathbf{99.2\%}$ |
| **SRM Audit** | $\chi^2 = 0.0000$, $p = 1.0000$ (Pass) |
| **Guardrails** | Session duration $+6.2\text{s}$ ($p < 0.0001$) \| Error rate $3.11\%$ vs. $3.26\%$ ($p = 0.2946$) |
| **Projected Impact** | $\approx 295$ incremental daily transfers |

## 📂 Contents

* **`complete_ab_test_report_GajiKu.ipynb`** — Full Colab notebook covering:
  * **Experimental Foundations:** Frequentist z-test, Beta-Binomial Bayesian inference, and anti-pattern checklist.
  * **Pre-Test Planning:** Power/MDE sizing, runtime feasibility, and pre-registered ship/iterate/stop criteria.
  * **Post-Test Audit:** SRM check, guardrail stability, cohort breakdowns, and business volume translation.
  * **Advanced Statistics:** Multiple-testing control (Bonferroni / Benjamini-Hochberg), formal interaction tests, bootstrap & non-parametric checks for skewed metrics, and $2 \times 2$ factorial MVT.
* **Visual Artifacts (`*.png`)** — 13 diagnostic charts and executive summary figures listed below.

## 🖼️ Repository & Visual Artifacts

| Artifact (`*.png`) | Focus / What It Shows |
| :--- | :--- |
| `ab_test_descriptive.png` | Descriptive metrics for CTA button color optimization over a 14-day runtime (conversion rate, session duration, error rate) |
| `ab_scenario_comparison.png` | Side-by-side comparison across 5 rollout/experimentation scenarios |
| `bayesian_ab_test.png` | Bayesian Beta-Binomial analysis framework and posterior modeling |
| `power_heatmap.png` | Power analysis sensitivity and feasibility trade-offs (MDE vs. sample size) |
| `power_visualization.png` | Power analysis visualizing Type I and Type II errors ($H_0$ vs. $H_1$ sampling distributions) and empirical statistical power curve (1,000 Monte Carlo runs) |
| `peeking_problem.png` | Continuous monitoring and Type I error inflation |
| `sequential_testing.png` | Sequential testing with Lan–DeMets alpha spending functions (cumulative and incremental) |
| `novelty_effect.png` | Novelty effect detection and empirical diagnostics |
| `segmented_analysis.png` | Segmented subgroup analysis comparing Android vs. iOS platform performance |
| `multiple_testing_problem.png` | Family-Wise Error Rate (FWER) inflation—why unadjusted multiple testing risks false discoveries |
| `multiple_testing_correction.png` | Multiple-testing correction comparison (Bonferroni vs. Benjamini-Hochberg) |
| `mvt_analysis.png` | Multivariate testing ($2 \times 2$ full factorial analysis) |
| `ab_test_slide_deck_final.png` | Final executive stakeholder summary slide deck |

## 🚀 How to Run

1. Open `complete_ab_test_report_GajiKu.ipynb` in **Google Colab**.
2. Run all cells sequentially from top to bottom to reproduce all statistical checks, anchor metrics, and visualizations.
