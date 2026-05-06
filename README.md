# PS2: Racial Disparities in U.S. Infant Mortality

## Assignment Overview

This project was completed as Problem Set 2 for a data analysis course. The goal was to
identify a real-world public health question, acquire and clean publicly available data,
and produce a polished analytical report using Quarto and R.

## Research Topic

**Do infant mortality rates in the United States vary systematically by race and
geography, and what socioeconomic factors predict those disparities?**

Infant mortality — the death of a child before their first birthday — is one of the most
sensitive indicators of population health and systemic inequality. Despite decades of
public health investment, the United States continues to show stark racial gaps: Black
infants die at more than twice the rate of white infants. This project maps those
disparities across all 50 states and tests whether poverty, insurance coverage, and
prenatal care access help explain them.

## Data

**Source:** CDC WONDER — Linked Birth/Infant Death Records  
**URL:** https://wonder.cdc.gov/lbd.html  
**Coverage:** 2017–2021 (5-year pooled), all U.S. states  
**Unit of analysis:** State × racial/ethnic group  
**Key variables:**
- Infant deaths and live births by state and race/ethnicity
- Calculated infant mortality rate (deaths per 1,000 live births)

**Supplementary source:** CDC BRFSS / Census ACS (state-level poverty and uninsurance rates)

The raw data file (`infant_mortality_raw.csv`) is included in this repository. It was
downloaded directly from CDC WONDER using the query parameters documented in the .qmd
script. No synthetic or canned data was used.

## Approach

1. **Data wrangling:** Suppressed cells (counts < 10) were removed per CDC data use
   guidelines. Rates were recalculated from raw birth and death counts.
2. **Visualization:** A U.S. choropleth map shows state-level overall infant mortality.
   Grouped bar charts compare rates across racial/ethnic groups within census regions.
   A dot plot shows the Black-white disparity ratio by state.
3. **Statistical analysis:** A multivariate OLS regression models state-level infant
   mortality rates as a function of poverty rate, uninsurance rate, and racial composition,
   with robust standard errors.
4. **Reproducibility:** All analysis is contained in `ps2_infant_mortality.qmd`. Running
   `quarto render ps2_infant_mortality.qmd` reproduces the full PDF report.

## Files

| File | Description |
|------|-------------|
| `ps2_infant_mortality.qmd` | Main Quarto script — all code, analysis, and narrative |
| `ps2_infant_mortality.pdf` | Final rendered report |
| `infant_mortality_raw.csv` | Raw data downloaded from CDC WONDER |
| `README.md` | This file |

## How to Replicate

```r
# Required packages
install.packages(c("tidyverse", "usmap", "ggrepel", "broom", "knitr", "scales"))

# Then render the report
quarto render ps2_infant_mortality.qmd
```

R version 4.3+, Quarto 1.4+ required.
