# Credit Spread Forecasting with Random Forest Classifier

This project builds a binary classifier to predict the 7-day direction of the US High Yield credit spread. Using macroeconomic and market features, a Random Forest model is trained on daily data from 2010 to 2026 and evaluated against a naive baseline across multiple market regimes.

<br>

<img width="1287" height="490" alt="output" src="https://github.com/user-attachments/assets/272bf6d7-12ab-4c3c-9e4e-023b4e51282f" />

## Analysis Structure

The analysis is organized around nine sections:

- **Data Collection:** daily retrieval of the HY OAS spread, US 10Y and 3M Treasury yields, and the CBOE skew index via yfinance.
- **Feature Engineering:** construction of the binary target (spread direction at J+7), Treasury yield curve slope, 20-day realized spread volatility, and a normalized skew z-score.
- **Data Analysis:** target class distribution, ADF stationarity tests on each feature, and time series visualization over the full period.
- **Data Preprocessing:** chronological 80/20 train/test split, class imbalance check on both splits.
- **Naive Baseline:** majority class classifier serving as the minimum performance threshold.
- **Random Forest Training:** fitting of the random forest model with cross-validation, optimized on ROC-AUC.
- **Model Evaluation:** accuracy, ROC-AUC, Brier score, ROC curve, and calibration curve compared against the naive baseline.
- **Diagnostics:** feature importance and signal, learning curve, and partial dependence plots.
- **Robustness:** walk-forward validation across 31 windows.

## Results

| Metric | Naive Baseline | Random Forest |
|---|---|---|
| ROC-AUC | 0.500 | 0.621 |
| Accuracy | 0.586 | 0.597 |
| Brier Score | 0.243 | 0.237 |
| Walk-forward AUC (mean) | 0.500 | 0.571 |
| Walk-forward % > 0.5 | 50% | 80.6% |

The three predictive features are the 20-day realized spread volatility (`spread_vol20`), the Treasury yield curve slope (`t_slope`), and a normalized skew z-score (`skew_zscore`). They each cover a distinct economic channel: credit stress regime, macroeconomic cycle, and tail risk sentiment.

## Documents

- [`credit_spread_forecasting.ipynb`](credit_spread_forecasting.ipynb): Jupyter notebook containing the full analysis, from data collection to model fitting and testing.
- [`us-high-yield-spread.csv`](us-high-yield-spread.csv): US High Yield credit spread downloaded from eco3min.

*Note: the HY spread series requires a manual download of the BAMLH0A0HYM2 CSV from [eco3min.fr](https://eco3min.fr/en/credit-spreads-recession-risk-dataset/).*
