### Diabetes Risk Analysis: Alabama vs California

#### Overview

End-to-end analysis of diagnosed diabetes using **13,894** adult respondents from the CDC BRFSS 2015 survey. Adults in Alabama report more diabetes than adults in California (**17.56% vs 10.45%**). This project asks whether the state itself matters, or whether the gap is explained by age, income and health. It also tests how well diabetes can be predicted in people the model has not seen.

## Final Model: Logistic Regression (9 predictors)

| Metric | Score |
| :--- | :---: |
| Test ROC-AUC | 0.821 |
| Cross-validated ROC-AUC | 0.832 |
| Recall at tuned cut-off (0.132) | 0.76 |
| Precision at tuned cut-off (0.132) | 0.30 |
| Balanced accuracy at tuned cut-off | 0.75 |

## Key Findings

- The Alabama odds ratio falls from **1.83 to 1.11** once age, sex, income, health and lifestyle are accounted for, so most of the gap is explained.
- High blood pressure (OR 2.29), general health (1.68 per step), age (1.21 per 5 years) and BMI (1.07 per point) are the strongest risk factors.
- These risk factors work almost identically in both states. Only general health differs (stronger in California).
- With survey weights the gap shrinks from 7.1 to about 3.2 points (13.90% vs 10.72%).
- The model catches about 76% of diabetes cases at a screening cut-off of 0.13, at the cost of more false alarms.
- Heavy drinking and being uninsured look protective, but this is probably reverse causation and under-diagnosis, not a real effect.

## Project Structure

```
diabetes-project/
├── Healthcareproject.ipynb
└── README.md
```

## Steps Covered

1. Data cleaning and recoding of BRFSS survey codes
2. Exploratory data analysis
3. Full and reduced logistic regression models
4. Nested models to see where the state gap goes
5. Multicollinearity check (VIF)
6. Separate state models and interaction tests
7. Train/test evaluation with cross-validation and cut-off selection
8. Survey weight sensitivity check

## Tools Used

Python | Pandas | NumPy | Statsmodels | Scikit-Learn | SciPy | Matplotlib | Seaborn | Jupyter Notebook

## Dataset

CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015, five-state file.

- 37,410 rows in the original file
- 20,551 respondents from Alabama and California
- 13,894 with complete answers (5,263 Alabama, 8,631 California)


## Installation

```
pip install pandas numpy scipy matplotlib seaborn statsmodels scikit-learn jupyter
```

## Conclusion

Diabetes is more common in Alabama, but most of that gap is explained by differences in age, income and especially health (blood pressure, BMI and self-rated health). Once these are accounted for, the Alabama effect is small and no longer statistically significant, although a small remaining difference cannot be ruled out. The main risk factors work almost the same way in both states, so the same health measures matter in each. A simple model using 9 predictors identify most people with diabetes (AUC about 0.82), which makes it useful for screening, not diagnosis. Because the data are a self-reported, one-year snapshot, these results show associations, not cause and effect

## Limitations

- BRFSS is a single snapshot, so results show associations, not cause and effect.
- All answers are self-reported and the outcome is *diagnosed* diabetes.
- About one third of respondents were dropped for missing answers, mostly income.
- The regressions are unweighted; only the prevalence check uses survey weights.
- Two states and one year only.

## Disclaimer

This is an academic project, not a medical tool. It must not be used to diagnose diabetes or to guide treatment.

## Author

Elizabeth Oluwafemi
LinkedIn: https://www.linkedin.com/in/elizabeth-oluwafemi/
