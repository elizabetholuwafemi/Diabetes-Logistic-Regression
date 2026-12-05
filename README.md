## What Factors Predict Diabetes? A Cross-State BRFSS Analysis Using Logistic Regression

### Project Overview
In raw survey data, adults in Alabama report much higher rates of diagnosed diabetes than adults in California (**17.56% vs. 10.45%**, a 7.11 percentage-point gap). In this project, I analyze **13,894** cleaned respondents from the Behavioral Risk Factor Surveillance System (BRFSS) to answer one core question: **Does living in Alabama independently increase diabetes risk, or is that state gap explained by differences in health, age, and income?**

To answer this from both an explanatory and predictive angle, I combine statistical inference (`statsmodels`) with supervised machine learning evaluation (`scikit-learn`).

---

### Key Findings
* **State residency does not explain the gap on its own (`Model 3` vs. `model_2`):** In a state-only baseline (`Model 3`), living in Alabama is strongly linked to higher diabetes odds (**OR = 1.825**, $p < 0.001$). However, in my main 9-predictor model (`model_2`), once clinical health, age, sex, and socioeconomic factors are controlled for, `is_Alabama` loses statistical significance ($p > 0.05$).
* **Demographics, income, and clinical health explain the state gap:**
  * Adding age and sex (`Model 4`) drops the Alabama Odds Ratio from **1.825 to 1.566**.
  * Adding income, education, health cost barriers, and insurance status (`Model 5`) lowers it further to **1.429**.
  * Adding clinical indicators—**high blood pressure (`High_BP`)**, **BMI**, and **self-rated general health (`General_Health`)** in **`model_2`** completely removes the remaining state effect.
* **Main Model (`model_2`) Key Risk Drivers:** Across the full 13,894-respondent sample, the strongest independent predictors of higher diabetes odds in `model_2` are **high blood pressure (`High_BP`)**, **higher BMI (`BMI`)**, **poorer self-rated general health (`General_Health`)**, **older age (`Age_5Yr`)**, and **lower household income (`Income`)** ($p < 0.001$).
* **Alabama vs. California Comparison (Stratified Models):** Fitting separate models inside Alabama (`is_Alabama == 1`) and California (`is_Alabama == 0`) shows that the same core risk factors drive diabetes in both states with very similar strength:
  * **High Blood Pressure (`High_BP`):** **OR = 2.21** in Alabama vs. **OR = 2.36** in California ($p < 0.001$)
  * **BMI (`BMI`):** **OR = 1.07** per unit in Alabama vs. **OR = 1.06** in California ($p < 0.001$)
  * **General Health (`General_Health`):** **OR = 1.51** in Alabama vs. **OR = 1.82** in California ($p < 0.001$)
  * **Age (`Age_5Yr`):** **OR = 1.21** per 5-year bracket in both Alabama and California ($p < 0.001$)

---

### Dataset & Feature Engineering
* **Source:** CDC Behavioral Risk Factor Surveillance System (BRFSS) survey data.
* **Sample Size:** **13,894** respondents across Alabama and California after removing missing/refused responses (`Don't know`, `Refused`, or missing codes such as code `14` in `X_AGEG5YR`). Overall sample diabetes prevalence is **13.1%**.
* **Binary Encoding (`0/1`):** Survey items were recoded into clean binary indicators (`is_Alabama`, `High_BP`, `Smoker`, `Cost_Barrier`, `Daily_Fruit`, `Daily_Veg`, `Inactive`, `Uninsured`, `Heavy_Drinker`, and `Female`), alongside numeric/ordinal scales for `BMI`, `Age_5Yr` (5-year age brackets), `General_Health`, `Income`, and `Education`.

---

### Modeling & Machine Learning Evaluation

###  Statistical Modeling (`statsmodels`)
* **Full vs. Reduced Models:** I first fit a 15-predictor logistic regression (`model_1`), then removed 6 non-significant variables (`Education`, `Cost_Barrier`, `Inactive`, `Daily_Fruit`, `Daily_Veg`, `Smoker`) while retaining `is_Alabama` alongside the 8 significant predictors to form a simpler 9-variable model (`model_2`).
* **Multicollinearity Check:** All predictors in `model_2` show Variance Inflation Factor (**VIF**) scores well below `5.0` (around `1.0–1.5`), confirming no distortion from overlapping variables.

####  Out-of-Sample Machine Learning Evaluation (`scikit-learn`)
To test how well the model generalizes to unseen respondents, I split the dataset into **70% training** (`X_train`, `y_train`) and **30% test** (`X_test`, `y_test`) sets (`random_state=42`) and fit an unpenalized `LogisticRegression(penalty=None)` classifier on the training set only.

Because only **13.1%** of respondents have diagnosed diabetes, I evaluated the test set at both the default `0.50` probability cutoff and a lower `0.20` cutoff:

| Evaluation Metric (Test Set, $n = 4,169$) | Default `0.50` Cutoff | Adjusted `0.20` Cutoff |
| :--- | :---: | :---: |
| **ROC-AUC** | **0.829** | **0.829** |
| **Precision** | 0.53 | 0.35 |
| **Recall (Sensitivity)** | 0.17 | 0.66 |
| **Balanced Accuracy** | 0.57 | 0.74 |
| **F1 Score** | 0.26 | 0.46 |

* **Threshold Trade-off:** At `0.50`, the model is overly strict catching only **91** of **534** true diabetes cases (`Recall = 0.17`). Lowering the cutoff to `0.20` catches **350** true cases (`Recall = 0.66`) and raises Balanced Accuracy to `0.74`, trading lower precision for higher recall.
* **No Overfitting:** Training and test set **ROC-AUC** and **Balanced Accuracy** scores match closely, confirming that the model generalizes cleanly without memorizing noise.

---

### Study Limitations
**Cross-sectional survey design:** BRFSS captures a single point in time, so these odds ratios show statistical associations rather than cause and effect.
**Self-reported answers and detection bias:** All variables rely on self-reported survey responses. In particular, uninsured respondents (`Uninsured`) show lower odds of *diagnosed* diabetes likely because reduced healthcare access leads to fewer formal diagnoses, not because lacking insurance protects against diabetes.
**Unweighted sample:** Because my goal was to test how risk factors relate to diabetes rather than estimate exact state-wide population totals, I did not apply BRFSS survey design weights (`X_LLCPWT`). Results describe my cleaned analytical sample of 13,894 respondents.s
