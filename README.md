# Wage Determinants and University Completion: Regression in R

MSc FinTech coursework (Predictive Analysis for Decision-Making, 7FNCE044W, University of Westminster, 2025). It uses the NLS80 survey of 935 US men to model what drives wages, who completes university, and how endogeneity biases OLS.

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)

## 1. What drives wages? (multiple linear regression)

- **Model:** `log(wage) ~ education + experience + tenure + IQ + age`
- **EDA:** distributions, box plots and a correlation matrix of all continuous variables.
- **Diagnostics:** variance inflation factors (VIF) for multicollinearity; Breusch-Pagan for heteroskedasticity, with heteroskedasticity-robust (sandwich) standard errors.
- **Key result:** each extra year of education is associated with about **8% higher wages**, holding experience, tenure, IQ and age fixed.

## 2. Who completes university? (logit vs probit)

- **Target:** `univ_edu` = 1 if the person has 16 or more years of education.
- **Predictors:** experience, tenure, IQ, age and mother's education.
- **Interpretation:** odds ratios and average marginal effects (`margins`).
- **Comparison:** AIC, BIC, ROC/AUC (`pROC`) and confusion matrices (`caret`). The **logit** model fit better, with lower AIC and BIC and a higher AUC.

## 3. Why OLS can mislead (Monte Carlo simulation)

- Simulated 1,000 datasets in which education is correlated with the error term, with a true education effect of 0.10.
- The OLS estimates of the education effect are systematically biased away from the true value. This shows why an instrumental variable is needed (one correlated with education but not with the error), and the report discusses suitable instruments.

## Files

| Path | Contents |
|---|---|
| `wage_analysis.R` | All code: EDA, OLS and diagnostics, logit/probit, simulation |
| `data/nls80.xlsx` | NLS80 dataset (Wooldridge) |
| `report.pdf` | Full report with tables and figures |

## How to Run

```r
install.packages(c("readxl","ggplot2","dplyr","corrplot","lmtest","car","ggpubr",
                   "sandwich","margins","pROC","caret","tidyr"))
source("wage_analysis.R")   # from the repository root
```

## Skills

R · OLS and regression diagnostics · robust standard errors · logit/probit and marginal effects · ROC/AUC · Monte Carlo simulation · endogeneity and IV reasoning
