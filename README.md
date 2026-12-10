# Mean-Variance Portfolio Choice and CAPM Tests for Four S&P 500 Stocks

An empirical study of monthly excess returns of four S&P 500 stocks from
different GICS sectors, with the S&P 500 as the market proxy and 13-week
US Treasury bills as the riskless asset.

| Stock | Ticker | GICS sector |
|---|---|---|
| Microsoft | MSFT | Information Technology |
| JPMorgan Chase | JPM | Financials |
| McDonald's | MCD | Consumer Discretionary |
| NextEra Energy | NEE | Utilities |

## What the analysis covers

1. **Summary statistics** of monthly excess returns (Oct 2021 - Sep 2026).
2. **Mean-variance optimal portfolio** of the riskless asset and the four
   stocks: maximum Sharpe ratio, optimal weights, gross exposure and the
   efficient frontier.
3. **Out-of-sample performance** of a rolling 60-month mean-variance strategy,
   compared with the equally weighted (1/N) portfolio and the S&P 500.
4. **CAPM regressions** and joint tests of zero alphas (Wald, exact F,
   likelihood-ratio and corrected likelihood-ratio statistics), with residual
   diagnostics (permutation test for white noise, Jarque-Bera test).
5. **Rolling 60-month betas** and CAPM expected returns from the security
   market line.

## Main findings

- In sample, the optimal portfolio reaches a monthly Sharpe ratio of 0.193,
  against 0.145 for the S&P 500.
- Out of sample, the rolling mean-variance strategy delivered a Sharpe ratio
  of -0.0191 with average gross exposure 2.54, below the 1/N portfolio
  (0.0842) and the S&P 500: estimation error inflates in-sample Sharpe ratios.
- Betas range from 0.434 (MCD) to 1.10 (MSFT); no alpha is significant and the
  joint test does not reject zero alphas (exact F test, p = 0.881).
- Rolling betas change by economically large amounts, although no
  first-to-last-window change is significant at the 5% level.

## Repository structure

```
portfolio_capm_analysis.Rmd   # all code, tables, figures and text
portfolio_capm_analysis.pdf   # rendered report
data/monthly_prices.csv       # monthly adjusted closes, Jan 2016 - Sep 2026
```

## How to reproduce

Requires R with the `rmarkdown` and `knitr` packages, and a LaTeX installation
for PDF output (e.g. `tinytex::install_tinytex()`).

```r
rmarkdown::render("portfolio_capm_analysis.Rmd")
```

If `data/monthly_prices.csv` is not present, the script downloads the data from
Yahoo Finance with `quantmod`. Yahoo occasionally revises historical prices,
so re-downloaded data may differ slightly from the saved file.
