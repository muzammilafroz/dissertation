# Monetary Policy Transmission and Sectoral Credit in India

**A Local Projections Analysis of the 2019 EBLR Reform**

M.A. Applied Economics dissertation, Centre for Development Studies, Thiruvananthapuram (Jawaharlal Nehru University), January 2026.
Supervisor: Prof. C. Veeramani.

## Question

In October 2019 the Reserve Bank of India required banks to link lending rates for retail and MSME loans to an external benchmark (the External Benchmark Lending Rate, EBLR), replacing the internal MCLR system. Under the old system, banks could keep loan rates insulated from policy changes. This study asks whether policy changes reached sectoral credit growth faster and more strongly after the reform.

## Data

- **Credit:** monthly sectoral deployment of non-food bank credit from RBI bulletins, July 2015 to March 2023, as month-on-month log growth.
- **Treated sectors** (covered by the mandate): housing, personal loans, and MSMEs.
- **Control sectors:** large industry, agriculture, and trade.
- **Policy surprises:** the high-frequency path factor of Lakdawala and Sengupta (2024), with the repo rate as a robustness check.
- **Controls** (lagged one month): industrial production (IIP), CPI, economic policy uncertainty, the USD/INR rate, and the effective federal funds rate.

## Method

- Local-projection difference-in-differences (LP-DiD), comparing treated and control sectors before and after October 2019, at horizons of 0 to 12 months.
- An LP-IV design was ruled out: first-stage F-statistics for the path factors were 0.26 to 2.30, far below the usual threshold of 10. The study therefore uses a reduced form.
- **Checks:**
  - pre-reform parallel trends (July 2016 to September 2019)
  - placebo treatment dates
  - large industry as a falsification test
  - alternative control groups

## Findings

These results are associations consistent with stronger transmission after the reform.

- Contractionary policy surprises slowed credit growth in the mandated sectors. The peak effect came at a six-month lag for housing and personal loans.
- MSME credit responded later, with a delay of about ten months.
- Large-industry credit, which stayed largely outside the mandate, showed no significant response.

## Files

| File | Contents |
|---|---|
| `Dissertation_Report-1.pdf` | The full report (44 pages) |
| `Presentation Dissertatioin.pdf` | Presentation slides (34 pages) |
| `modelling_using_direct_lp (2).ipynb` | Python notebook: data preparation, shock selection, descriptive statistics, the local projections, and the robustness checks |

## Running the notebook

The notebook uses pandas, NumPy, statsmodels, SciPy, matplotlib and seaborn. It reads its data from CSV exports of a Google Sheet, so it needs an internet connection. Run it top to bottom in Jupyter or Google Colab.

## Reference

Lakdawala, A. and Sengupta, R. (2024). Measuring monetary policy shocks in emerging economies: Evidence from India. *Journal of Money, Credit and Banking*.
