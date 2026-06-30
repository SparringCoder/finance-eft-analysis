# ETF Portfolio Performance Analysis (2020–2025)

## Overview
This project analyzes a diversified ETF portfolio across five market segments — U.S. large cap, technology, small cap, banking, and gold — using five years of real market data (2020–2025). The analysis covers cumulative returns, annualized volatility, risk-adjusted performance (Sharpe ratio), and cross-asset correlation to evaluate how each ETF performed both independently and as part of a portfolio.

## Tools
- Python (pandas, numpy, matplotlib, yfinance) — via Google Colab
- Tableau Public — interactive dashboard

## Portfolio Composition
| ETF | Segment |
|---|---|
| SPY | U.S. Large Cap (S&P 500 benchmark) |
| QQQ | Nasdaq 100 (tech-heavy growth) |
| IWM | Russell 2000 (small cap) |
| KBE | Banking sector |
| GLD | Gold (alternative asset / hedge) |

This mix was designed to mirror common investment product categories in wealth management — equity, sector, and alternative assets — and to test whether diversification across segments meaningfully reduces portfolio risk.

## Data Source
Real historical daily closing prices pulled directly from Yahoo Finance using the `yfinance` Python library. Date range: January 1, 2020 – December 31, 2025 (1,506 trading days).

## Key Findings

**1. QQQ delivered the highest raw return but GLD won on a risk-adjusted basis**
QQQ led all ETFs with a cumulative return of +197% over the 5-year period, driven by the AI and technology boom of 2023–2024. However, GLD delivered a +177% return at only 16.35% annualized volatility — the lowest of any ETF in the portfolio. Its Sharpe ratio of 0.94 outperformed QQQ (0.73), SPY (0.63), IWM (0.32), and KBE (0.29), making it the best risk-adjusted performer despite finishing second in raw returns.

**2. KBE was the worst performer by every metric**
The banking ETF delivered the lowest cumulative return (+53%) while carrying the highest annualized volatility (34.80%) — the worst possible combination for an investor. The 2023 regional banking crisis (Silicon Valley Bank, Signature Bank) heavily impacted this sector and it did not recover within the analysis window.

**3. No ETF crossed the 1.0 Sharpe ratio threshold**
A Sharpe ratio above 1.0 is generally considered good risk-adjusted performance. None of the five ETFs crossed this threshold, which is consistent with the market conditions in this period — the COVID crash (2020), aggressive Fed rate hikes (2022), and the banking sector stress (2023) all created elevated volatility across the board.

**4. GLD is the only true diversifier in this portfolio**
Correlation analysis revealed that the four equity ETFs (SPY, QQQ, IWM, KBE) are heavily correlated with each other — SPY and QQQ at 0.9364, IWM and SPY at 0.8664. Despite holding five ETFs, the equity sleeve moves largely as one. GLD's correlation to every equity ETF sits between -0.026 and 0.141 — near zero across the board — mathematically confirming its role as a portfolio hedge rather than a return driver.

## Tableau Dashboard
Interactive dashboard covering all four analyses:
[View on Tableau Public](https://public.tableau.com/app/profile/sneha.bhandari/viz/Finance-ETF-Analysis/ETFPortfolioPerformanceAnalysis20202025)

## Python Techniques Demonstrated
- Real market data retrieval via yfinance API
- Daily and cumulative return calculations using pandas
- Annualized volatility calculation using the square root of time rule
- Sharpe ratio calculation (risk-adjusted return vs. risk-free rate)
- Correlation matrix construction and heatmap visualization
- Multi-metric summary table construction and CSV export for Tableau

## Files
- `etf_portfolio_analysis.ipynb` — full Python notebook with all analysis and charts
- `etf_summary.csv` — summary metrics per ETF (return, volatility, Sharpe)
- `cumulative_returns.csv` — daily cumulative return series for all ETFs
- `daily_returns.csv` — daily percentage returns for all ETFs
- `correlation_matrix.csv` — pairwise correlation matrix across all ETFs
