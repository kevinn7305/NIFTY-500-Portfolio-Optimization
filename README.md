# NIFTY 500 Portfolio Optimization

**Multi-metric stock screening, Monte Carlo optimization and an out-of-sample test on Indian equities**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange) ![Data](https://img.shields.io/badge/Data-Yahoo%20Finance-purple)


📄 **Full report:** [NIFTY500_Portfolio_Optimization_Report.pdf](NIFTY500_Portfolio_Optimization_Report.pdf)

---

## 1. Summary

This project builds a long-only, 40-stock portfolio from the NIFTY 500 universe and tests whether it beats the NIFTY 500 index on a risk-adjusted basis.

1. **Select** 40 stocks from 277 candidates using five hard filters and a composite score built from eight return and risk metrics.
2. **Weight** them by simulating 10,000 random portfolios and picking the maximum Sharpe ratio and minimum volatility mixes.
3. **Test** the result in-sample against the index, then re-run the whole pipeline on a 70/30 chronological split to check whether the edge survives on data the optimizer never saw.

**Headline finding:** the in-sample portfolio looks excellent (Sharpe 1.81 vs 0.33 for the index), but on held-out data the edge shrinks sharply (Sharpe 0.20 vs −0.43). The portfolio still beat the index out of sample, but by far less than the in-sample numbers suggest. This gap is the main lesson of the project.

---

## 2. Data

| Item | Detail |
|---|---|
| Source | Yahoo Finance via `yfinance`; constituent list scraped from the Wikipedia NIFTY 500 page |
| Prices | Adjusted daily closing prices (splits and dividends included), `.NS` suffix for NSE tickers |
| Window | 3 years of daily data, 6 Nov 2023 to 5 Nov 2026 (741 trading days, 740 daily returns) |
| Benchmark | NIFTY 500 price index (`^CRSLDX`) |
| Universe | 500 tickers requested, **277 kept**, 223 dropped for incomplete price history |
| Risk-free rate | 6% per year (approximate Indian government bond yield) |
| Trading days | 252 per year |

**Cleaning rule.** Any stock with a missing price on any date is dropped (`dropna(axis=1)`). The covariance matrix needs every stock to share the same dates. The cost is that recent listings and stocks with data gaps are removed (see [Limitations](#7-limitations)).

---

## 3. Methodology

### 3.1 Metrics computed for every stock

| Metric | Formula | Why it is used |
|---|---|---|
| **CAGR** | (P_end / P_start)^(1/years) − 1 | Compounded yearly growth. An average of daily returns overstates growth when prices swing a lot. |
| **Annual volatility** | std(daily returns) × √252 | Standard measure of total risk. |
| **Maximum drawdown** | min(wealth / running peak − 1) | Worst fall from a peak. Catches deep crashes that volatility can hide. |
| **Beta** | Cov(stock, market) / Var(market) | Sensitivity to the index. Used to avoid extremely defensive or aggressive names. |
| **Sortino ratio** | (CAGR − Rf) / downside deviation | Penalizes only downside swings, since investors dislike losses, not gains. |
| **Calmar ratio** | CAGR / \|max drawdown\| | Return earned per unit of worst-case loss. |
| **Information ratio** | mean active return × 252 / tracking error | Consistency in beating the NIFTY 500. |
| **Momentum** | P_now / P_(252 days ago) − 1 | Recent winners tend to keep winning in the short run (Jegadeesh and Titman, 1993). |

### 3.2 Stock selection (277 → 50 → 40)

**Five hard filters** (all must pass):

| Filter | Reason |
|---|---|
| CAGR > 0 | Only stocks that grew wealth |
| Annual volatility < 40% | Caps total risk |
| Beta between 0.5 and 1.5 | Market-like sensitivity |
| Momentum > 0 | Positive 12-month trend |
| Max drawdown > −40% | Avoids deep crashes |

**Result: 50 stocks passed.** Because at least 40 qualified, the screened set is used. (If fewer than 40 had passed, the code falls back to ranking the full universe.)

**Composite score.** Each of the eight metrics is converted to a percentile rank between 0 and 1. Volatility and beta are inverted so that lower is better. The eight ranks are averaged with equal weights and the **top 40** are kept. Percentile ranks put metrics with different units on one scale, and equal weights avoid subjective choices.

Top five by composite score:

| Stock | CAGR | Volatility | Sortino | Max drawdown | Beta | Score |
|---|---|---|---|---|---|---|
| DIVISLAB | 44.3% | 25.3% | 2.45 | −18.2% | 0.71 | 0.938 |
| FEDERALBNK | 34.5% | 24.9% | 1.78 | −18.1% | 0.85 | 0.880 |
| LAURUSLABS | 87.5% | 32.6% | 3.86 | −18.7% | 1.10 | 0.845 |
| KARURVYSYA | 45.6% | 34.0% | 1.89 | −23.1% | 1.11 | 0.785 |
| TVSMOTOR | 41.8% | 27.0% | 2.03 | −26.2% | 1.07 | 0.785 |

### 3.3 Monte Carlo optimization

1. Annualize the mean returns (μ) and covariance matrix (Σ) of the 40 stocks (× 252).
2. Draw **10,000** random weight vectors from a Dirichlet distribution (`seed = 42`). Each is long-only and sums to 100%.
3. For each portfolio compute return = w·μ, volatility = √(wᵀΣw), Sharpe = (return − 6%) / volatility.
4. Select the **maximum Sharpe** and **minimum volatility** portfolios.

| Portfolio | Return | Volatility | Sharpe |
|---|---|---|---|
| Maximum Sharpe | 36.71% | 17.04% | 1.80 |
| NIFTY 500 index | 10.64% | 14.55% | n/a |

![Efficient frontier approximation](assets/efficient_frontier.png)

Each dot is one random portfolio, coloured by Sharpe ratio. The NIFTY 500 sits well below the cloud. Random search is transparent and easy to audit, but 10,000 draws only *approximate* the true optimum, which is why the final test uses a proper optimizer.

### 3.4 Allocation (maximum Sharpe, no weight cap)

![Optimal allocation](assets/optimal_allocation.png)

| Max Sharpe | Weight | Min volatility | Weight |
|---|---|---|---|
| Laurus Labs | 17.98% | Apollo Hospitals | 18.59% |
| Eicher Motors | 10.33% | Titan | 13.05% |
| CG Power | 7.75% | ICICI Bank | 6.21% |

The top three names hold 36.06% of the max-Sharpe portfolio. This concentration motivates the 10% cap used in the out-of-sample test.

---

## 4. In-sample results (full 3 years)

![Portfolio vs benchmark, in-sample](assets/insample_vs_benchmark.png)

| Metric | Optimized portfolio | NIFTY 500 |
|---|---|---|
| Ending value of ₹100 | **₹276.73** | ₹131.87 |
| Total return | 176.73% | 31.87% |
| CAGR | 40.43% | 9.67% |
| Annualized volatility | 17.04% | 14.55% |
| Maximum drawdown | −13.70% | −19.76% |
| Sharpe ratio | 1.81 | 0.33 |

> ⚠️ **This comparison is in-sample.** The stocks were picked and the weights optimized on the same data used to evaluate them, so these figures are optimistic by construction. They show what the method *found*, not what an investor *would have earned*.

---

## 5. Out-of-sample validation (70/30 chronological split)

To test whether the result holds on unseen data, the entire pipeline (metrics, screening, ranking, optimization) is re-run using **training data only**, and the resulting portfolio is held through the test period.

| Setting | Value |
|---|---|
| Training period | 7 Nov 2023 to 10 Dec 2025 (509 days) |
| Test period | 11 Dec 2025 to 5 Nov 2026 (219 days) |
| Optimizer | SciPy SLSQP, maximize Sharpe |
| Constraints | Long-only, fully invested, **max 10% per stock** |
| Portfolio mechanics | Buy-and-hold, weights drift, no rebalancing |
| Transaction costs | 10 bps on purchase and on sale |
| Tax | Simplified 20% on positive net gain at exit (assumption, not a tax calculation) |

![Out-of-sample performance](assets/out_of_sample.png)

| Metric (test period) | Optimized portfolio | NIFTY 500 |
|---|---|---|
| Gross ending value of ₹100 | ₹107.00 | ₹98.24 |
| Net ending value of ₹100 | ₹105.43 | ₹98.24 |
| Gross total return | 7.00% | −1.76% |
| Net total return | 5.43% | −1.76% |
| Gross CAGR | 8.10% | −2.03% |
| Net CAGR | 6.28% | −2.03% |
| Annualized volatility | 17.85% | 15.43% |
| Maximum drawdown | −16.05% | −14.94% |
| Sharpe ratio | 0.20 | −0.43 |

The benchmark is shown gross (no costs or tax). Volatility, drawdown and Sharpe use gross daily returns.

### In-sample vs out-of-sample

| | Training (expected) | Test (realized) |
|---|---|---|
| Portfolio return | 48.41% | 8.10% (gross CAGR) |
| Portfolio volatility | 15.90% | 17.85% |
| Sharpe ratio | 2.67 | 0.20 |

The optimizer expected a Sharpe of 2.67 and realized 0.20. Expected return fell by roughly 40 percentage points and volatility rose. This is the classic overfitting pattern in mean-variance optimization: optimizers amplify estimation error in historical means.

---

## 6. Conclusions

- The multi-metric screen plus optimization produces a portfolio that **dominates the NIFTY 500 in-sample** on return, drawdown and Sharpe ratio.
- **Out of sample the edge persists in direction but not in size.** The portfolio returned +7.0% gross against −1.76% for the index, with a positive Sharpe against a negative one, but with higher volatility and a slightly deeper drawdown.
- Imposing a **10% weight cap** forces diversification, but several names still sit at the cap (CHOICEIN, FORTIS, CUMMINSIND, MUTHOOTFIN, BHARTIARTL).
- **In-sample numbers should never be read as expected performance.** A hold-out test is essential for any optimization result.

---

## 7. Limitations

1. **Survivorship bias.** Current constituents are used for the whole history, and 223 stocks without complete histories were dropped. Historical point-in-time membership data would be needed to remove this.
2. **Benchmark inconsistency.** Stock returns use adjusted prices (dividends included), while `^CRSLDX` is a price index (no dividends). This tilts the comparison in the portfolio's favour. The NIFTY 500 Total Returns Index would be the fair benchmark.
3. **Single short test window.** One chronological split with 219 test days is a small sample. Results could change materially with a different split. Rolling or walk-forward validation would be more robust.
4. **Estimation error.** Historical mean returns are noisy inputs to the optimizer, and the 3-year window covers one market regime.
5. **Cost and tax assumptions.** 10 bps per side and a flat 20% tax are simplifications. No rebalancing, slippage or market-impact costs are modelled.
6. **Random-search optimizer (full-sample step).** 10,000 Dirichlet draws only approximate the optimum, and that step has no weight cap.
7. **Methodology differences between stages.** The full-sample step measures momentum over 252 days and the out-of-sample step over 126 days. The full-sample Sortino ratio uses CAGR in the numerator, while the out-of-sample version uses annualized mean return. These are reasonable choices but make the two stages not strictly like-for-like.
8. **Data and scraping dependencies.** The ticker list depends on the layout of a Wikipedia page, and `yfinance` data can change or be revised.

> This project is for educational purposes only and is **not investment advice**. Past performance does not guarantee future returns.

---

## 8. Repository structure

```
.
├── README.md
├── NIFTY500_Portfolio_Optimization.ipynb   # full analysis with outputs
├── NIFTY500_Portfolio_Optimization.pptx    # presentation slides
├── NIFTY500_Portfolio_Optimization_Report.pdf  # full written report
├── requirements.txt
└── assets/
    ├── efficient_frontier.png
    ├── optimal_allocation.png
    ├── insample_vs_benchmark.png
    └── out_of_sample.png
```

## 9. How to run

```bash
git clone <your-repo-url>
cd <your-repo-name>
pip install -r requirements.txt
jupyter notebook NIFTY500_Portfolio_Optimization.ipynb
```

Run the cells in order. Data is downloaded live from Yahoo Finance, so results will differ from those reported here as the date window moves forward. The reported results use data up to **5 Nov 2026**.

## 10. Tech stack

Python, pandas, NumPy, SciPy (`minimize`, SLSQP), Matplotlib, yfinance, lxml / html5lib (for `pd.read_html`).

## 11. Possible extensions

- Walk-forward validation with periodic rebalancing
- Benchmark against NIFTY 500 TRI
- Shrinkage covariance estimators (e.g. Ledoit-Wolf) and robust return estimates
- Point-in-time constituents to remove survivorship bias
- Alternative objectives: minimum variance with return targets, risk parity, CVaR
