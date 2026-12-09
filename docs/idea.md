# Describe the Idea

As part of a trading ideas systematic exploration, I need to identify which financial technical indicators and oscillators could effectively spot momentum and/or mean reversion or reverting trading conditions on FOREX instruments. As part of this project, RSI (Relative Strength Index) is one of the oscillator that I'm evaluating.

This is for my own business, I'm a money manager and I need to grow my algorithmic trading portfolio.


The outcome of this is a set of metrics evaluated on a set of trades calculated from a vectorized back-testing process designed and implemented upon the oscillator analysis.

# Apps

The main app to use for the research is Jupyter Lab, with Python and set of libraries. By the end of the process, ideally I will need a tool that is not listed: JForex `https://www.dukascopy.com/swiss/english/platforms/jforex/`
Python ecosystem.


# New Task Chain

## Starting point

This is the starting repo `https://github.com/TheQuantick/RSI-screening`

## Chain Vision

The following is the sequence of tasks:

1. EDA. Breakdown the oscillator in its components to understand how does it model the price action across its range of values. Outcome: Jupyter Notebook with momentum and reversion strategy design (entry/hold/exit).
2. Back-testing: Calculate trades based on Task 1 specifications and finally calculate evaluation metrics: Profit and Loss (P&L) , Expected Profit per Trade (EF), Sharpe ratio, Maximum Drawdown and Profit Factor.
3. JForex Validation. Implement the previous trading strategies as Dukascopy bank strategies to run them on the strategy tester and compare the trades and the metrics against the back-tested set abd finally get a GO/NO-GO for a deeper research. Thresholds are:

- P&L Annualized (in excess of T-Bill)  >= 6%
- Sharpe Ratio (in excess of T-Bill)  >= 0.65
- Maximum drawdown < 10% 
- Expected profit per trade (pips) > 4 and net > 0.1R (R=Risk)
- Sample size > 200 trades.


## Task complexity

- Volume of data: 10 years of data multiple timeframes, multiple instruments.
- Using vectorization over traditional loops also requires expertise.
- Use of a proprietary library developed mor than 2 years ago.
- Understanding concepts like look-ahead bias could drastically impact the back-testing results and lead to wrong conclusions.
- Understanding the metrics used in this project requires also knowledge.















