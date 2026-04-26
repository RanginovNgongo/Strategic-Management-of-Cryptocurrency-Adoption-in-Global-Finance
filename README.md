# Comparative Analysis of Asset Volatility and Correlation: Cryptocurrencies vs. S&P 500

## Project Overview
This project provides a quantitative analysis of the relationship between major cryptocurrencies (Bitcoin and Ethereum) and the traditional stock market (S&P 500). Using Python and the `yfinance` API, the study explores daily return distributions, descriptive statistics, and Pearson correlation coefficients to assess whether digital assets serve as diversifiers or move in tandem with traditional equities.

## Key Features
- **Automated Data Retrieval:** Fetches real-time historical data from Yahoo Finance.
- **Descriptive Statistics:** Calculation of mean returns, standard deviation (volatility), and min/max moves.
- **Correlation Matrix:** Quantification of the relationship between BTC, ETH, and the S&P 500.
- **Professional Visualizations:** - Cumulative Growth (Log Scale)
  - Volatility Comparison Bar Charts
  - Daily Return Distributions

## Technical Stack
- **Language:** Python 3.x
- **Libraries:** - `pandas`: Data manipulation
  - `yfinance`: Financial data acquisition
  - `matplotlib` & `seaborn`: Data visualization
  - `scipy`: Statistical testing (Pearson Correlation)

## Installation & Usage
To run the analysis locally, ensure you have the necessary libraries installed:

```bash
pip install pandas matplotlib yfinance scipy seaborn
