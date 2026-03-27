# Advertising-Budget-Optimization-Statistical-Diagnostics-OLS-
This project goes beyond fitting a basic predictive model; it performs a deep-dive statistical audit on an Ordinary Least Squares (OLS) Multiple Linear Regression model.
The objective is to predict sales based on advertising investments across three channels (TV, Radio, and Newspaper), optimize the marketing budget by identifying statistically insignificant spend, and rigorously validate the model's underlying mathematical assumptions to ensure reliable 90% Prediction Intervals for future business campaigns.

## 🎯 Strategic Business Findings
* **Identification of Zero-ROI Channels:** Hypothesis testing revealed that the "Newspaper" variable was statistically insignificant ($p$-value = 0.839). 
* **Model Parsimony & Efficiency:** By eliminating the underperforming channel, the model maintained an $R^2$ of 0.899 while the global F-statistic drastically improved from 405.2 to 612.0.
* **Investment Insights:** The coefficients demonstrated that Radio advertising yielded nearly double the conversion rate per dollar spent compared to Television.

## 🔬 Statistical Audit & Assumption Testing
A critical component of this project is the manual deconstruction and validation of the OLS mathematical assumptions:

1. **Error Independence (Autocorrelation):** * **Metric:** Durbin-Watson = 2.038
   * **Conclusion:** Perfect independence. Campaign results do not artificially inflate or deflate subsequent events (no spillover effect).
2. **Normality & Outliers:** * **Metrics:** Jarque-Bera = 24.66, Kurtosis = 4.783 (Leptokurtic).
   * **Conclusion:** The residuals deviate from perfect normality due to heavy tails. This indicates the presence of historical outliers—specific campaigns that generated extreme sales variations unexplained by standard ad spend.
3. **Variance Stability (Homoscedasticity):**
   * **Metrics:** White's Test for Heteroscedasticity ($p$-value = 0.0013).
   * **Deep Dive:** A manual matrix calculation ($n \times R^2$) of the auxiliary regression revealed that isolated variables (TV or Radio alone) maintained constant variance ($p > 0.80$). The heteroscedasticity was successfully traced to the **interaction effect** between massive simultaneous TV and Radio budgets, creating unpredictable "synergy" spikes in sales.

## 🛠️ Technical Solution & Implementation
To correct the instability caused by the heteroscedasticity without discarding the valid coefficients, the model was refitted using **Huber-White Robust Standard Errors (HC3)**. 

This advanced econometric correction mathematicaly "immunized" the model against the unstable variance, allowing for the calculation of highly accurate and realistic **90% Prediction Intervals** to assess risk for individual future campaigns.

## 💻 Tech Stack
* **Python** * **Statsmodels** (OLS estimation, HC3 Robust Errors, White's Test)
* **SciPy** (Skewness, Kurtosis with Fisher's correction)
* **Pandas & NumPy** (Matrix algebra, manual Lagrangian multiplier calculations)
