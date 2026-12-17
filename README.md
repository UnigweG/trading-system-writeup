# Algorithmic Trading System: write-up

An automated, rules-based trading system for FX and metals, with a backtesting and walk-forward validation framework.

> **Educational, not financial advice.** This is a description of a personal engineering project. It is not a recommendation to trade, and nothing here should be read as investment advice. Trading carries a risk of loss. There is no source code in this repository,. The only performance figures are the clearly labelled historical backtest results in the Results section.

## What it does

The system watches a small set of markets, decides when conditions match a trend-following pullback setup, sizes each position from a fixed risk budget, and refuses to trade when risk limits are breached. A separate backtesting framework replays history through the same pipeline so changes can be tested before they are trusted.

## Who it is for

It is a personal project, built to learn how a trading system is engineered end to end: data, signals, risk, execution and validation. It is not a product and not offered to others.

## Stack

Python, MetaTrader 5 (broker connection), Pandas, NumPy. Tested with a mock broker so the full pipeline runs without a live connection.

## My role

Individual project. I designed and built all of it: the signal logic, risk layer, backtesting engine, walk-forward validation, and the test suite.

## Methodology

- **Markets:** FX pairs and metals (gold and silver). An equity-index instrument was part of earlier iterations and was dropped.
- **Timeframes:** signals on 4-hour bars, with the daily chart used to confirm the direction of the larger trend.
- **Entry idea:** trade with the daily trend. Wait for a pullback inside it, confirmed by momentum and moving-average alignment and a minimum trend strength, then enter when momentum resumes. The aim is a better entry price than chasing a breakout.
- **Exits:** every trade has a stop-loss and a profit target, both set as multiples of recent volatility (ATR).
- **Regime awareness:** a market-regime detector classifies conditions (trending, ranging, volatile) so a strategy only runs where it is meant to.

## Risk controls

- **Fixed fractional sizing:** each trade risks 1% of account equity. Position size is calculated from the distance to the stop, which is itself volatility-based (ATR), so wider-stop trades get smaller positions.
- **Minimum reward to risk:** trades below a minimum reward-to-risk ratio are rejected in the backtest engine.
- **Exposure limits:** a cap on concurrent open trades, and a cap on trades per asset class so correlated positions cannot pile up.
- **Daily loss limit:** a hard daily loss limit that shuts the bot down when reached.
- **Total drawdown limit:** a peak-to-trough limit on account equity (10% in the backtest configuration), checked before any signal is routed.
- **Operational safeguards:** reconnection handling, a daily reset, state recovery, and an audit log of decisions.

## Backtest approach

- Event-driven simulation on historical OHLCV bars, including commission, spread and slippage assumptions.
- **Walk-forward validation:** rolling windows with 12 months of training data followed by 3 months of out-of-sample testing, so results are not tuned to a single period.
- Metrics computed per run: win rate, profit factor, expectancy, average win and loss, maximum drawdown, Sharpe, Sortino and Calmar ratios, and longest losing streak.

## Results

Backtested 2020-2026 on an earlier configuration of the H4 trend-pullback strategy (rolling 12-month train / 3-month test walk-forward): about 58% win rate, Sharpe about 1.4, maximum drawdown about 6.3%.

These are historical backtest results, not live results, and not advice. They were recorded on 22 March 2026, before later configuration changes (risk per trade set to 1%, instrument list changed), so they do not describe the current setup. Past results do not predict future results.

What I will stand behind now is the engineering: a tested pipeline (an end-to-end test suite runs from market data to a simulated order), explicit risk limits, and a validation method designed to avoid overfitting.

## Limits

- Backtests use historical data and simulated fills. Real execution differs.
- Past results do not predict future results.
- A small number of markets over a limited period is a narrow sample.

## Status and dates

Built in March 2026 (strategy, validation framework and risk configuration). It is a research and engineering project, not a trading service. The source code stays private.

## Links

- Portfolio: https://ceoportfolio.vercel.app
- LinkedIn: https://www.linkedin.com/in/gabrielunigwe
