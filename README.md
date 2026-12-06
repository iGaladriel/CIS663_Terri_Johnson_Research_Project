# Contract Type Influence on Government Contract Cost Overruns

**Author:** Terri Johnson  
**Course:** CIS 663 – Statistical Analysis Research Project  
**Date:** December 6, 2026  

---

## Project Overview
This quantitative, comparative study investigates whether contract pricing structure influences post-award cost overrun percentages in U.S. Department of Defense (DoD) procurement. Analyzing **93,443 completed global DoD contracts** exceeding $350,000 from **FY 2022 through FY 2026** (sourced from USAspending.gov), this project evaluates whether **cost-reimbursement** contracts (FAR Subpart 16.3) generate higher mean cost overrun percentages than **fixed-price** contracts (FAR Subpart 16.2).

---

## Key Findings
* **Sample Breakdown:** Of the 93,443 completed contracts analyzed, **89.01% (n = 83,170)** were fixed-price and **10.99% (n = 10,273)** were cost-reimbursement awards.
* **Higher Mean Overruns & Dispersion:** Cost-reimbursement contracts experienced significantly higher mean ceiling-adjusted cost growth (**M = 54.77%**, SD = 446.00%; Mdn = 0.00%, IQR = 26.70%) compared to fixed-price contracts (**M = 16.59%**, SD = 218.00%; Mdn = 0.00%, IQR = 0.00%).
* **Hypothesis Test Results:** Both a one-tailed Welch’s two-sample *t*-test (*t* = 8.55, *df* = 10,887, *p* < 2.2 × 10⁻¹⁶) and a Mann-Whitney *U* test (*W* = 504,270,787, *p* < 2.2 × 10⁻¹⁶, rank-biserial *r* = 0.1804) confirmed statistically significant higher cost growth under cost-reimbursement pricing structures.
* **Robustness Across Subgroups:** Sensitivity analyses confirmed that cost-reimbursement awards incurred materially higher cost overruns among modified contracts (> ±0.01% ceiling change) as well as across both **Non-R&D** (*p* = 5.01 × 10⁻²⁸¹) and **R&D** (*p* = 4.62 × 10⁻⁵⁶) portfolios.

---

## Repository Contents
* **`Contract-Type-Influence-on-Government-Contract-Cost-Overruns.Rmd`** – Complete R Markdown script containing data cleaning, collapsing, assumption checks, hypothesis tests, sensitivity analyses, and `ggplot2` visualizations.
* **`Contract-Type-Influence-on-Government-Contract-Cost-Overruns.docx`** – Knitted Microsoft Word research report combining narrative, code, statistical output, and figures.
* **`contracts_clean.rds`** – Cleaned, contract-level analytic dataset (N = 93,443) ready for immediate reproducibility.
* **`chart1_boxplot_overruns.png` / `chart2_histogram_overruns.png` / `chart3_outcome_breakdown.png`** – High-resolution (300 DPI) visualizations generated during analysis.

---

## Reproducibility Instructions
Because the raw bulk USAspending.gov CSV files exceed GitHub's file size limits, the raw ingestion (`ingest-raw-data`) and transaction collapsing (`clean-and-collapse`) chunks in the `.Rmd` file are set to `eval=FALSE` for documentation. 

To reproduce the analysis and re-knit the Word report:
1. Download or clone this repository into a single local folder.
2. Open `Contract-Type-Influence-on-Government-Contract-Cost-Overruns.Rmd` in **RStudio**.
3. Ensure required packages are installed (`arrow`, `car`, `data.table`, `dplyr`, `ggplot2`).
4. Click **Knit** (`Ctrl + Shift + K`); the script will load `contracts_clean.rds` directly and execute all statistical tests and visualizations.
