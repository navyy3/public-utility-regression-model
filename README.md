# public-utility-regression-model
Hotazel Steam Forecasting — AFM 244 Week 11
Created by Aarya Desai | Client: Chapman Wealth Management Fund

Project Overview
This notebook builds a time series revenue forecasting model using quarterly sales data for publicly traded companies. The primary focus is Apple Inc. (AAPL), with Nintendo Co. Ltd. (NTDOY) as a participation activity.

The goal is to forecast future quarterly revenue by introducing time as an independent variable and layering in dummy variables to capture seasonal patterns (e.g. product launch quarters).

Dataset
File: qSales_2024.csv

Quarterly sales data pulled from Compustat, covering 277 rows × 16 columns across multiple companies. Key columns used:

Column	Description
tic	Ticker symbol (e.g. AAPL, NTDOY)
datadate	Quarter end date
fqtr	Fiscal quarter (1–4)
saleq	Quarterly revenue (USD millions)
Methodology
The notebook follows a 4-step time series forecasting process:

Step 0 — Visualize Plot revenue over time to identify trends and seasonal patterns before modelling.

Step 1 — Introduce Time Add a time column (t = 1, 2, 3, ...) so the regression model can capture the upward trend in revenue over time.

Step 2 — Add Dummy Variables Create binary dummy variables (0 or 1) to flag quarters with known seasonal spikes — for example, Apple's fiscal Q1 (holiday season iPhone sales) or Nintendo's Q3/Q4 (holiday game releases).

Step 3 — Multiple Regression Run OLS regression using statsmodels with combinations of time, dummy variables, and interaction terms (time × dummy) to see which model fits best.

Models Built
Apple (AAPL)
Model	Variables	Notes
model1	time	Baseline time-only model
model_dummy	time, iphone_dv, iphone_interaction	Adds fiscal Q1 iPhone dummy + interaction term
Apple revenue equation (with dummy):

Revenue = -11,044 + 933×time + (-10,422)×iphone_dv + 578×(time × iphone_dv)
Key insight: Apple's fiscal Q1 (fqtr == 1) captures the holiday iPhone sales spike. The interaction term allows the slope of revenue growth to differ in Q1 vs other quarters.

Nintendo (NTDOY)
Model	Variables	MAPE
model_time	time only	58.5%
model_q3	time + q3_dv	67.1%
model_q4	time + q4_dv	60.4%
model_q3_q4	time + q3_dv + q4_dv	65.1%
model_interaction	time + q3_dv + q4_dv + interactions	Best fit
Nintendo revenue equation (full interaction model):

Revenue = 2,066 + (-12.96)×time + 3,013×q3_dv + 1,368×q4_dv
          + (-21.74)×q3_interaction + (-31.27)×q4_interaction
Key insight: Nintendo's Q3 (Dec quarter) consistently spikes due to holiday game and console sales. Q4 shows a smaller but notable bump. The negative interaction terms mean the seasonal premium shrinks slightly over time, possibly due to market saturation.

Train / Test Split
A standard 75/25 split is used throughout:

dt4training = df[:int(0.75 * len(df))]   # first 75% of rows
dt4testing  = df[int(0.75 * len(df)):]   # last 25% of rows
Evaluation Metric
MAPE — Mean Absolute Percentage Error

Measures average prediction error as a percentage of actual revenue. Lower is better.
Hotazel Steam Forecasting — AFM 244 Week 11
Created by Aarya Desai | Client: Chapman Wealth Management Fund

Project Overview
This notebook builds a time series revenue forecasting model using quarterly sales data for publicly traded companies. The primary focus is Apple Inc. (AAPL), with Nintendo Co. Ltd. (NTDOY) as a participation activity.

The goal is to forecast future quarterly revenue by introducing time as an independent variable and layering in dummy variables to capture seasonal patterns (e.g. product launch quarters).

Dataset
File: qSales_2024.csv

Quarterly sales data pulled from Compustat, covering 277 rows × 16 columns across multiple companies. Key columns used:

Column	Description
tic	Ticker symbol (e.g. AAPL, NTDOY)
datadate	Quarter end date
fqtr	Fiscal quarter (1–4)
saleq	Quarterly revenue (USD millions)
Methodology
The notebook follows a 4-step time series forecasting process:

Step 0 — Visualize Plot revenue over time to identify trends and seasonal patterns before modelling.

Step 1 — Introduce Time Add a time column (t = 1, 2, 3, ...) so the regression model can capture the upward trend in revenue over time.

Step 2 — Add Dummy Variables Create binary dummy variables (0 or 1) to flag quarters with known seasonal spikes — for example, Apple's fiscal Q1 (holiday season iPhone sales) or Nintendo's Q3/Q4 (holiday game releases).

Step 3 — Multiple Regression Run OLS regression using statsmodels with combinations of time, dummy variables, and interaction terms (time × dummy) to see which model fits best.

Models Built
Apple (AAPL)
Model	Variables	Notes
model1	time	Baseline time-only model
model_dummy	time, iphone_dv, iphone_interaction	Adds fiscal Q1 iPhone dummy + interaction term
Apple revenue equation (with dummy):

Revenue = -11,044 + 933×time + (-10,422)×iphone_dv + 578×(time × iphone_dv)
Key insight: Apple's fiscal Q1 (fqtr == 1) captures the holiday iPhone sales spike. The interaction term allows the slope of revenue growth to differ in Q1 vs other quarters.

Nintendo (NTDOY)
Model	Variables	MAPE
model_time	time only	58.5%
model_q3	time + q3_dv	67.1%
model_q4	time + q4_dv	60.4%
model_q3_q4	time + q3_dv + q4_dv	65.1%
model_interaction	time + q3_dv + q4_dv + interactions	Best fit
Nintendo revenue equation (full interaction model):

Revenue = 2,066 + (-12.96)×time + 3,013×q3_dv + 1,368×q4_dv
          + (-21.74)×q3_interaction + (-31.27)×q4_interaction
Key insight: Nintendo's Q3 (Dec quarter) consistently spikes due to holiday game and console sales. Q4 shows a smaller but notable bump. The negative interaction terms mean the seasonal premium shrinks slightly over time, possibly due to market saturation.

Train / Test Split
A standard 75/25 split is used throughout:

dt4training = df[:int(0.75 * len(df))]   # first 75% of rows
dt4testing  = df[int(0.75 * len(df)):]   # last 25% of rows
Evaluation Metric
MAPE — Mean Absolute Percentage Error

Measures average prediction error as a percentage of actual revenue. Lower is better.

pctError = abs(actual - predicted) / actual
MAPE = pctError.mean()
Prediction intervals are generated using get_prediction().summary_frame(alpha=0.2) for an 80% confidence interval, providing upper and lower bounds rather than a single point estimate.

Libraries Used
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm
How to Run
Upload qSales_2024.csv to your Google Drive and mount it, or place it in the same directory as the notebook.
Run all cells top to bottom.
To forecast a different company, filter qSales by a different tic symbol and repeat Steps 1–3.
Key Takeaways
Time series forecasting is less precise than cross-sectional regression — always report a range rather than a single prediction.
Dummy variables let the model capture real-world patterns (seasonality, product launches, leadership changes) that pure time trends miss.
Interaction terms allow the slope of growth to differ across seasons, not just the level.
MAPE above 50% signals the model is struggling — adding more meaningful dummy variables or using a non-linear model may improve fit.
pctError = abs(actual - predicted) / actual
MAPE = pctError.mean()
Prediction intervals are generated using get_prediction().summary_frame(alpha=0.2) for an 80% confidence interval, providing upper and lower bounds rather than a single point estimate.

Libraries Used
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm
How to Run
Upload qSales_2024.csv to your Google Drive and mount it, or place it in the same directory as the notebook.
Run all cells top to bottom.
To forecast a different company, filter qSales by a different tic symbol and repeat Steps 1–3.
Key Takeaways
Time series forecasting is less precise than cross-sectional regression — always report a range rather than a single prediction.
Dummy variables let the model capture real-world patterns (seasonality, product launches, leadership changes) that pure time trends miss.
Interaction terms allow the slope of growth to differ across seasons, not just the level.
MAPE above 50% signals the model is struggling — adding more meaningful dummy variables or using a non-linear model may improve fit.
