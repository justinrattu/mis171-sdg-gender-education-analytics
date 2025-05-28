# Global Development Analytics: Gender Equality, Education & the Human Development Index (SDG 4 & 5)

**MIS171 — Business Analytics | Deakin Business School | Trimester 1, 2025**

## Overview

This repository contains a three-part business analytics case study that investigates how **gender equality (SDG 5)** and **quality education (SDG 4)** relate to the **Human Development Index (HDI)** across 149 countries. The underlying dataset combines real, publicly sourced country-level indicators — GDP/GNI per capita, education expenditure, the Gender Parity Index (GPI), the Gender Inequality Index (GII), the Gender Development Index (GDI), female parliamentary representation, maternal mortality, access to electricity, internet speed, and the Environmental Performance Index (EPI) — compiled from the UNDP Human Development Reports, the World Bank, and Our World in Data.

Working as a business analyst, the brief across the three assignments was to progressively explore this dataset, quantify the statistical relationships between gender equality, education, and human development, and translate the findings into policy-style recommendations for raising HDI in lower-income regions.

> **Note on scope:** this is a statistics/analytics coursework project, not a commercial case study — the "case" is the real multi-country SDG dataset described above, analysed end-to-end using Excel-based descriptive statistics, probability, inferential statistics, and regression.

## The Business Questions

1. **How unevenly is gender equality distributed globally, and how does it relate to development outcomes?**
2. **Can we estimate the probability that a country in a given gender-equality or income bracket reaches a target HDI or gender-parity level?**
3. **With what confidence can we state the average HDI of low- vs. high-income countries, and is there statistically significant evidence that a given income group has already reached the "high development" benchmark of 0.7?**
4. **Which factors — region, gender inequality, female political representation, access to electricity — significantly predict a country's HDI, and by how much?**

## Methods & Key Findings

### Assignment 1 — Descriptive Analysis (`assignment-1-descriptive-analysis/`)
Exploratory analysis of the full 149-country dataset using Excel PivotTables, PivotCharts and a summary dashboard, profiling the distribution of countries by GDI group, HDI group, income group and region, and cross-tabulating indicators such as average GII by region and GDI group, and average HDI by region and gender-disparity group.

### Assignment 2 — Probability, Confidence Intervals & Hypothesis Testing (`assignment-2-inferential-statistics/`)
The data reveal uneven patterns in gender equality across countries: Gender Development Index (GDI) Group 1 (highest equality) represents 41.61% of countries, while Group 4 has only 6.71%, with Groups 2, 3 and 5 making up 17.45%, 18.12% and 16.11% respectively. The average Human Development Index (HDI) is 0.73, with a median of 0.76, and HDI ranges from 0.394 to 0.967 across countries.

- **Bivariate/correlation analysis:** countries with better gender equality (high GDI) tend to have better overall development (high HDI). Europe leads in Environmental Performance Index (EPI) with an average of 58.77, while Africa and Asia score lower at 35.07 and 35.33. Women's representation in parliament has little relationship with development (0.19 correlation), while education spending and gender inequality show a slight negative connection (-0.34), and the strongest relationship is between the Gender Inequality Index (GII) and HDI (-0.92).
- **Probability:** countries in the highest gender-equality group (GDI Group 1) have a 60.08% chance of scoring above 0.8 in overall development, while the lowest-income countries (Income Group 1) have only a 14.51% chance of having balanced Gender Parity Index (GPI) values between 0.98 and 1.02.
- **Confidence intervals (98%):** the mean HDI of the lowest income group is estimated at 0.475 (98% CI ≈ 0.445–0.505) and the highest income group at 0.895 (98% CI ≈ 0.877–0.913) — with 98% certainty, the poorest countries (Income Group 1) have the lowest average development score, while the wealthiest countries (Income Group 4) have the highest.
- **Hypothesis testing:** a one-sample, right-tailed t-test (α = 0.02, i.e. 98% confidence) was used to test whether each income group's mean HDI exceeds the 0.7 "high development" benchmark. For the low-income group the test statistic (t ≈ -19.14) fell well short of the critical value, so there is not enough evidence to show that the HDI of the low-income group is above 0.7; for the high-income group the test statistic (t ≈ 26.34) exceeded the critical value, so there is sufficient evidence to prove that the HDI of the high-income group is greater than 0.7.

### Assignment 3 — Correlation & Regression Forecasting (`assignment-3-regression-forecasting/`)
Building on Assignment 2, a correlation matrix was used to screen the full indicator set and remove redundant/insignificant variables, followed by a multiple linear regression to model HDI from the remaining significant predictors.

- **Final regression equation** (n = 149, R² = 0.908, Adjusted R² = 0.905, F = 283.79, p ≈ 0.000):

  `HDI = 0.8673 − 0.0412·(Asia) − 0.0436·(Europe) − 0.6856·(GII) − 0.0017·(Female parliamentary representation) + 0.0018·(Access to electricity %)`

- The model predicts a country's HDI starting from a base of 0.8673: being in Asia or Europe lowers the predicted HDI by 0.0412 and 0.0436 respectively (relative to the African/low-income baseline), each one-unit increase in the Gender Inequality Index lowers HDI by 0.6856, each percentage point of female parliamentary representation lowers HDI by 0.0017, and each percentage point of electricity access raises HDI by 0.0018.
- Worked prediction example — a European country with GII = 0.055, 35% female parliamentary representation and 100% electricity access: point estimate HDI ≈ 0.909; we can be 98% confident the *true average* HDI for such countries lies between 0.900 and 0.918, and 98% confident an *individual* such country's HDI lies between 0.797 and 1.022.
- **Recommendations:** to raise HDI, countries should pursue gender equality across reproductive health, empowerment and the labour market to lower the Gender Inequality Index, since this is shown to significantly improve HDI; and countries should expand access to electricity, since this positively affects HDI by enabling improvements in education, healthcare and the economy.

## Visuals

| Global distribution of GDI groups | Country counts by HDI group, split by GDI group |
|---|---|
| ![GDI group distribution](assets/gdi-group-distribution.png) | ![HDI by GDI group](assets/hdi-by-gdi-group.png) |

## Tools Used
- **Microsoft Excel**: PivotTables/PivotCharts, descriptive statistics, `NORM.DIST`/`T.DIST` probability functions, confidence interval and t-test formulas, `LINEST`/Data Analysis ToolPak regression, dashboarding.
- Statistical techniques: descriptive statistics, correlation analysis, probability distributions, confidence intervals, one-sample hypothesis testing, multiple linear regression with dummy variables.

## Repository Structure
```
README.md
LICENSE
.gitignore
assignment-1-descriptive-analysis/    # PivotTable/dashboard exploration of the full dataset
assignment-2-inferential-statistics/  # Probability, confidence intervals & hypothesis testing (Excel + Word + PDF)
assignment-3-regression-forecasting/  # Correlation & multiple regression modelling (Excel + Word)
assets/                                # Chart exports used in this README
```

## Author
Rafael Justin Rattu — Business Analytics, Deakin University
