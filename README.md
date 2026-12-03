# Qfin: Quantitative Finance Projects

A collection of quantitative finance projects in Python, built to understand derivatives pricing and volatility trading from first principles. The work runs from stochastic process simulation and Monte Carlo option pricing up to a full data pipeline and a backtested, delta-hedged implied volatility mean reversion strategy on SPY options.

<p align="center">
  <img src="plot-image.png" alt="Monte Carlo vs Black-Scholes convergence and simulated price distributions" width="850"/>
  <br/>
  <em>Monte Carlo pricing of a European call converging to the Black-Scholes price, with the simulated log-returns (normal) and terminal prices (log-normal) checked against their analytical densities.</em>
</p>

## Highlights

- **Implied volatility mean reversion strategy** on 3 years of SPY option data (Oct 2023 to Nov 2026), with Ornstein-Uhlenbeck calibration, a multi-factor entry signal, daily delta hedging, and walk-forward evaluation (Sharpe, Sortino, max drawdown, win rate).
- **End-to-end data pipeline** combining ThetaData option history, FRED Treasury yields and Yahoo Finance prices, with implied volatility solved per contract by Brent's method and Greeks computed under Black-Scholes-Merton with dividends.
- **Monte Carlo pricing engine** for European and path-dependent options (Asian, lookback, and all four barrier types), with 95% confidence intervals and validation against Black-Scholes.
- **Performance work**: a fully vectorised NumPy Monte Carlo compared against a naive loop over 1,000,000 paths, and precomputed group indices for fast trade lookups in the backtest.
- **Live market data** streaming from Interactive Brokers (TWS API) with real-time option price, IV and Greek updates.

## Projects

### 1. Implied volatility mean reversion strategy (`Models/`)

The main project. The hypothesis is that short-dated SPY implied volatility overshoots after spikes and reverts towards a long-run level, so selling volatility once a spike starts to fade, with the directional risk hedged out, should capture that reversion.

**How it works**

1. **Constant-maturity IV surface.** For each moneyness bucket (strike/spot between 0.945 and 1.055) and each date, build a 14-day constant-maturity implied volatility, interpolating linearly across nearby expiries when no 14-day contract exists.
2. **Mean reversion model.** On a rolling window, regress IV in 5 days on IV today (an AR(1), the discrete form of an Ornstein-Uhlenbeck process). The slope and intercept give the reversion speed κ, the long-run mean θ, and the half-life ln(2)/κ. Only buckets where the fit implies genuine mean reversion (0 < slope < 1) are traded.
3. **Composite signal.** Each candidate trade is scored from:
   - the rolling z-score of IV (how stretched IV is against its recent history),
   - the distance of IV from the fitted long-run mean θ,
   - the half-life (faster reversion scores higher),
   - recent underlying return momentum,
   - option vega (exposure to the move being traded).
4. **Entry timing.** Rather than selling into a spike, the strategy waits until IV has turned, trading below 90% of its recent peak, before entering.
5. **Execution and hedging.** The position sells calls at the bid, buys back at the ask about 5 trading days later, and delta-hedges daily with the underlying, so P&L reflects the volatility move rather than the direction of SPY. Position size is capped by quoted size.
6. **Evaluation.** The first third of the sample is held out to calibrate the signal threshold, and performance is reported on the rest, with P&L broken down by signal strength to check the signal is monotonic.

**Results** <!-- TODO(Danny): fill in from the latest run of Models/mean_reversion.py, or delete this table if you'd rather not publish numbers yet -->

| Metric | Value |
|---|---|
| Test period | TBD |
| Number of trades | TBD |
| Win rate | TBD |
| Annualised Sharpe ratio | TBD |
| Annualised Sortino ratio | TBD |
| Max drawdown | TBD |

`Models/mean_reversion_2025test.py` is an earlier, simpler version of the strategy (z-score and distance filters only), kept for comparison.

### 2. Data pipeline (`Data Collection/`)

- `data_collection.py` pulls end-of-day SPY option history (up to 30 DTE) from ThetaData in batches and saves it as Parquet, then merges it with the 1-month Treasury yield from the FRED API as the risk-free rate and SPY daily closes from Yahoo Finance.
- `cleaning.py` builds the modelling dataset: forward prices adjusted for dividend yield, log-moneyness, implied volatility per contract (Black-Scholes inverted with Brent's method), delta, realised volatility over each option's remaining life, and the 14-day constant-maturity IV grid used by the strategy.

### 3. Monte Carlo option pricing (`Brownian MC/`)

- `brownian.py` simulates and plots standard, arithmetic and geometric Brownian motion, using threads to generate the paths in parallel.
- `montecarlo.py` prices a European call by Monte Carlo under geometric Brownian motion and compares it with the closed-form Black-Scholes price. It plots convergence of the estimate and its standard error as paths increase, checks the simulated distributions against the normal and log-normal densities, and times a vectorised implementation against a Python loop.
- `montecarlo-extension.py` extends the engine to path-dependent options: Asian, lookback, and up/down knock-in/knock-out barrier calls. It reports a 95% confidence interval, verifies in-out parity (knock-in + knock-out = vanilla), and produces interactive Plotly charts of barrier option price against barrier level.

### 4. Interactive Brokers market data (`IBKR/`)

`ibapitest.py` and `ibapi_run.py` connect to TWS through the official `ibapi` client, subscribe to option market data for SPY, AAPL and GOOGL, and stream timestamped option prices, implied volatility and Greeks, with a live-updating plot. `implied_vol_surface.py` is the start of a live IV surface built on the same connection.

## Tech stack

**Language:** Python <br/>
**Numerical and statistics:** NumPy, SciPy (root finding, regression, distributions), pandas <br/>
**Data:** ThetaData, FRED API, yfinance, Parquet, PySpark <br/>
**Visualisation:** Plotly, Matplotlib <br/>
**Brokerage API:** Interactive Brokers TWS API (`ibapi`) <br/>

## Concepts covered

Black-Scholes-Merton pricing and Greeks (delta, vega, gamma) · implied volatility inversion · geometric Brownian motion · Monte Carlo methods and variance of estimators · exotic options (Asian, lookback, barrier) · Ornstein-Uhlenbeck processes and half-life estimation · volatility risk premium · delta hedging · backtesting and risk-adjusted performance metrics.

## Running the code

Requires Python 3.10 or later. <!-- TODO(Danny): confirm the Python version you use -->

```bash
git clone https://github.com/kashcmp/Qfin-.git
cd Qfin-
pip install numpy scipy pandas matplotlib plotly yfinance
```

The Monte Carlo projects run on their own with no external data:

```bash
python "Brownian MC/montecarlo.py"            # European call vs Black-Scholes
python "Brownian MC/montecarlo-extension.py"  # prompts for Asian, lookback or barrier
python "Brownian MC/brownian.py"              # Brownian motion paths
```

The strategy needs the option dataset, which is not included in the repository because of data licensing and size:

1. Install the extra dependencies: `pip install thetadata pyspark pyarrow requests`.
2. Run the collection steps in `Data Collection/data_collection.py` with a ThetaData subscription and a free [FRED API key](https://fred.stlouisfed.org/docs/api/api_key.html).
3. Run `Data Collection/cleaning.py` to build `calls.csv` and the IV grid.
4. Run `Models/mean_reversion.py` to run the backtest and print performance statistics.

The IBKR scripts need `ibapi` and Trader Workstation or IB Gateway running locally with the API enabled on port 7497 (paper trading).

## Status and next steps

This is an active learning repository, so some scripts are exploratory. Planned work:

- Refine the entry signal (the latest commit adds exit timing that waits for the IV spike to fade) <!-- TODO(Danny): edit to match what you're actually working on next -->
- Extend the strategy to puts and other underlyings
- Finish the live implied volatility surface from IBKR data
- Package shared pricing code into a module with unit tests

## About

Built by **[Your name]**, [course and year] at [university]. [LinkedIn] · [email] <!-- TODO(Danny): fill in, or delete this section -->
