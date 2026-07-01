# Quantitative Analysis Notebook

A comprehensive Jupyter notebook for backtesting trading strategies with technical indicators and performance metrics.

## Features

- **Data Loading**: Load historical price data from CSV or generate sample data
- **Technical Indicators**: 
  - Simple Moving Averages (SMA)
  - Exponential Moving Averages (EMA)
  - MACD (Moving Average Convergence Divergence)
  - RSI (Relative Strength Index)
  - Bollinger Bands
  - ATR (Average True Range)
- **Strategy Templates**:
  - Moving Average Crossover
  - RSI-based strategies
  - Custom strategy template
- **Backtesting Engine**: Simulates trading with commission costs
- **Performance Metrics**:
  - Total and Annualized Returns
  - Sharpe Ratio
  - Sortino Ratio
  - Maximum Drawdown
  - Win Rate
- **Visualizations**: 
  - Price charts with buy/sell signals
  - Portfolio value comparison
  - Drawdown analysis
  - Technical indicator plots

## Installation

```bash
pip install -r requirements.txt
```

## Usage

1. Open the notebook:
```bash
jupyter notebook quant_analysis.ipynb
```

2. Run the cells sequentially to:
   - Load or generate market data
   - Calculate technical indicators
   - Define and test trading strategies
   - Run backtests
   - Analyze performance metrics
   - Visualize results

## Can I Run Backtests on Mobile?

While you can view and interact with Jupyter notebooks on mobile devices, running computationally intensive backtests on mobile has limitations:

**Challenges:**
- Limited CPU performance
- Restricted memory (RAM)
- Battery drain
- Thermal throttling

**Recommended Approach:**
- Use cloud platforms like **Google Colab** or **Kaggle** that you can access from mobile but execute on cloud servers
- Run backtests on desktop/server and view results on mobile
- Use Jupyter Notebook apps with remote server connections

## Customization

Modify the `custom_strategy()` function in the notebook to implement your own trading logic. Combine multiple technical indicators and conditions to create sophisticated strategies.

## Example Output

The notebook generates:
- Trading signals (buy/sell points)
- Performance metrics dashboard
- Multi-panel visualization with:
  - Price action and moving averages
  - Portfolio performance vs buy-and-hold
  - Drawdown analysis
  - RSI indicator

## Data Format

If using your own CSV data, ensure it has these columns:
- Date
- Open
- High
- Low
- Close
- Volume

## Notes

- The sample data generator uses random walk simulation for demonstration
- Commission costs are configurable in the backtest function
- All strategies use vectorized operations for efficiency
- Performance metrics assume 252 trading days per year
