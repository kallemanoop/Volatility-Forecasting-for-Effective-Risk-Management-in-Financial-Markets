# Volatility Forecasting for Effective Risk Management in Financial Markets

## Problem statement
Volatility is central to risk measurement and portfolio sizing. The project asks whether conditional volatility forecasts improve risk management for an equity exposure, and which methods produce the most useful forecasts during both normal and extreme market conditions.

## Data
Daily closing prices for the S&P 500 index from January 2015 through July 2025. Data source cited is the Federal Reserve Economic Data service.

## Experimental design
- Training period is 2015 through 2019. This is used to fit models and to reserve the COVID period as a strict out of sample test.  
- Test period is 2020 01 01 through 2025 07 31. This includes the February March 2020 market shock and subsequent regimes.  
- Models are updated rolling for models that require it, while the machine learning model is trained on the in sample window and evaluated recursively out of sample.

## Models implemented
- GARCH 1 1 as the baseline parametric conditional variance model. A simple heuristic GARCH with fixed parameters is also used as a benchmark.  
- Historical volatility windows, specifically a 21 day window and a 63 day window.  
- Exponentially weighted moving average in the spirit of RiskMetrics.  
- Random Forest regression as the machine learning benchmark. The Random Forest predicts next day variance using lagged returns as features. Lags 1 through 5 of returns are used as inputs.

## Forecast output and transformations
- All models produce a variance forecast. Where volatility is required for scaling, the square root of predicted variance is taken to obtain forecast standard deviation.  
- Forecasts are compared directly to realized variance, typically proxied by squared daily returns, when computing MSE and MAE.

## Metrics for model comparison
- Statistical accuracy metrics: mean squared error MSE and mean absolute error MAE of variance forecasts.  
- Diebold Mariano test for differences in forecast errors.  
- Economic metrics from a volatility targeting strategy: realized portfolio volatility, Sharpe ratio, maximum drawdown, and 95% Value at Risk.

## Volatility targeting strategy
- Each day compute scaling factor s t as Target Volatility divided by the model forecast sigma hat t.  
- Cap leverage at 3.0 to avoid extreme exposure.  
- The strategy scales a full investment in the S&P 500 by s t to target a constant ex ante volatility.

## Key empirical findings present in the document
- GARCH 1 1 provides a robust baseline and outperforms a long lookback historical window in statistical error and in reducing drawdowns during stress.  
- A short window historical volatility, 21 day, often performed as well or slightly better than GARCH in this dataset and delivered strong protection during COVID 19.  
- The Random Forest delivered the highest Sharpe over the full test period and produced the largest wealth growth in the sample, but it exhibited higher tail risk and more variable exposures than simpler models.  
- During extreme stress in 2020 the more adaptive models offered better protection and recovered faster. Simpler long window methods failed to adapt and suffered larger drawdowns.

## Selected numerical comparisons from the appendix
Variance MSE
- GARCH 1 1 : 4.51e 07  
- Random Forest : 4.67e 07  
- Hist 21 day : 4.95e 07  
- Realized 21 day : 4.95e 07  
- Hist 63 day : 5.38e 07

Strategy performance summary full period
- GARCH 1 1 Sharpe 0.7296, Max drawdown 0.2164, VaR 95% 0.0182  
- Hist 21 day Sharpe 0.7742, Max drawdown 0.2169, VaR 95% 0.0176  
- Random Forest Sharpe 0.8180, Max drawdown 0.2462, VaR 95% 0.0213

The document reports that differences between GARCH and the 63 day historical approach are statistically meaningful, while differences among GARCH, the 21 day window, and the Random Forest are smaller and in some comparisons not statistically significant.

## Reproducibility and artifacts referenced in the document
- A notebook named main forecasting ipynb performs data cleaning, estimations, and exports forecasts.  
- A requirements text file is included for dependency control.  
- Figures and tables in the document illustrate forecast tracking, regime heatmaps, and cumulative wealth traces for each strategy.

## What this README does not claim
- No claim is made that any machine learning architecture beyond Random Forest was used.  
- No claim is made about multivariate volatility models or extensions that are not present in the document.  
- No claim is made about hyper parameter choices beyond what is described.

## Next steps suggested by the study
- Extend to multiple assets or a multivariate volatility framework if the objective is a portfolio beyond a single equity exposure.  
- Explore regime switching models and incorporate transaction cost adjustments to measure realistic net performance.  
- Run robustness checks on training split and on rolling re estimation frequency.

