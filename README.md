# PPO-Optuna Tuned Stock Trading Agent

A sophisticated reinforcement learning trading agent that uses Proximal Policy Optimization (PPO) with automated hyperparameter tuning via Optuna to learn optimal trading strategies.

![Python](https://img.shields.io/badge/python-v3.8+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Status](https://img.shields.io/badge/status-educational-yellow.svg)

## 🚀 Project Overview

This project implements an intelligent trading agent using state-of-the-art reinforcement learning techniques. The agent learns to make buy, sell, or hold decisions by interacting with a simulated trading environment, optimizing its strategy through trial and error to maximize portfolio returns.

### Key Features

- **🧠 Reinforcement Learning**: Uses PPO (Proximal Policy Optimization) algorithm for decision making
- **⚡ Automated Optimization**: Leverages Optuna for hyperparameter tuning
- **📊 Professional Analytics**: Comprehensive performance analysis using QuantStats
- **🎯 Risk Management**: Implements position sizing and risk controls
- **📈 Visualization**: Rich plotting and performance monitoring
- **🔬 Educational Focus**: Thoroughly documented code for learning purposes

## 🏗️ Architecture

```
Trading Agent Architecture
├── Environment (gym-anytrading)
│   ├── Historical AAPL Data
│   ├── Trading Actions (Buy/Sell/Hold)
│   └── Reward Calculation
├── PPO Agent (stable-baselines3)
│   ├── Policy Network
│   ├── Value Network
│   └── Training Loop
├── Optuna Optimization
│   ├── Hyperparameter Search
│   ├── Trial Management
│   └── Best Parameter Selection
└── Performance Analysis
    ├── QuantStats Metrics
    ├── Visualization
    └── Risk Analysis
```

## 📋 Requirements

### Dependencies

```bash
pip install gymnasium
pip install gym-anytrading
pip install stable-baselines3
pip install optuna
pip install quantstats
pip install matplotlib
pip install pandas
pip install numpy
```

### System Requirements

- Python 3.8 or higher
- 4GB+ RAM (for Optuna optimization)
- Modern CPU (optimization can be computationally intensive)

## 🚀 Quick Start

### 1. Clone and Setup

```bash
git clone <repository-url>
cd PPO_Optuna_tuned_Stock_Trading_Agent
pip install -r requirements.txt  # Create this file with dependencies
```

### 2. Run the Notebook

1. Open `notebook.ipynb` in Jupyter Lab or VS Code
2. Run all cells sequentially
3. Monitor the optimization process and results

### 3. Key Sections

- **Environment Setup**: Data loading and environment configuration
- **Optuna Optimization**: Automated hyperparameter tuning (most time-consuming)
- **Model Training**: PPO agent training with optimal parameters
- **Trading Simulation**: Live trading simulation with performance tracking
- **Analysis**: Comprehensive performance reports and visualizations

## 📊 Dataset

The project uses Apple Inc. (AAPL) historical stock data:

- **Source**: AAPL.csv (included)
- **Columns**: Date, Close
- **Format**: Daily closing prices
- **Usage**: Training and simulation environment

## 🔧 Configuration

### Key Parameters

```python
# Environment Configuration
WINDOW_SIZE = 10        # Lookback window for observations
INITIAL_BALANCE = 100000  # Starting capital ($100k)
TRADE_FRACTION = 0.10   # Trade 10% of capital per action
RANDOM_SEED = 2024      # For reproducibility

# Optuna Optimization Ranges
learning_rate: 1e-5 to 1e-2
gamma: 0.9 to 0.9999
clip_range: 0.1 to 0.3
```

### Customization Options

- Modify `N_TRIALS` in Optuna section for more/fewer optimization trials
- Adjust `TRADE_FRACTION` for different position sizing strategies  
- Change `total_timesteps` for longer/shorter training periods
- Replace AAPL data with other stock data (maintain same format)

## 📈 Performance Metrics

The project tracks comprehensive performance metrics:

### Financial Metrics
- **Total Return**: Percentage gain/loss
- **Sharpe Ratio**: Risk-adjusted returns
- **Maximum Drawdown**: Largest peak-to-trough decline
- **Volatility**: Standard deviation of returns
- **Sortino Ratio**: Downside risk-adjusted returns

### Trading Metrics
- **Total Trades**: Number of buy/sell actions
- **Win Rate**: Percentage of profitable trades
- **Action Distribution**: Buy vs. Sell frequency
- **Portfolio Evolution**: Net worth over time

## 🎯 Results Interpretation

### Expected Outcomes

- **Without Optimization**: Highly variable results, often negative returns
- **With Optuna Optimization**: Significantly improved and more consistent performance
- **Key Learning**: Demonstrates the critical importance of proper hyperparameter tuning

### Performance Analysis

The QuantStats report provides institutional-grade analytics including:
- Risk-return profile
- Drawdown analysis  
- Rolling performance metrics
- Statistical distributions
- Performance attribution

## ⚠️ Important Disclaimers

### Educational Purpose Statement

**This project is developed for educational purposes only.** It is designed to demonstrate:
- Reinforcement learning applications in finance
- Hyperparameter optimization techniques
- Professional software development practices
- Financial data analysis methods

### Financial Disclaimer

🚨 **NOT FINANCIAL ADVICE**: This project is not intended to provide financial advice and should not be construed as such. Key limitations include:

- **Historical Performance**: Results based on past data do not guarantee future performance
- **Simulation Environment**: Does not account for real-world factors like:
  - Transaction costs and fees
  - Market impact and slippage
  - Liquidity constraints
  - Market regime changes
- **Risk Warning**: Real trading involves substantial risk of loss
- **Professional Consultation**: Always consult qualified financial professionals before making investment decisions

## 🎓 Educational Context

This project was inspired by DataCamp's reinforcement learning curriculum and serves as a practical implementation of concepts learned in their courses. It demonstrates:

- Applied machine learning in finance
- Modern software development practices
- Professional code documentation
- Comprehensive testing and analysis

## 🛠️ Technical Implementation

### Architecture Decisions

- **PPO Algorithm**: Chosen for stability and sample efficiency in continuous environments
- **Optuna Framework**: Selected for advanced hyperparameter optimization capabilities
- **gym-anytrading**: Provides standardized trading environment interface
- **QuantStats**: Professional-grade financial analysis and reporting

### Code Structure

```
├── notebook.ipynb          # Main implementation notebook
├── AAPL.csv               # Historical stock data
├── spreedsheet_finance.jpg # Project banner image
└── README.md              # This file
```

## 🤝 Contributing

This is an educational project. Contributions are welcome in the form of:

- Bug fixes and improvements
- Additional documentation
- Performance optimizations
- New features (with educational value)
- Code quality enhancements

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **DataCamp**: For inspiration and foundational learning materials
- **OpenAI Gymnasium**: For the reinforcement learning framework
- **Stable-Baselines3**: For the PPO implementation
- **Optuna**: For the optimization framework
- **QuantStats**: For professional financial analytics

## 📞 Support

For questions or issues related to this educational project:

1. Check the notebook comments and documentation
2. Review the troubleshooting section below
3. Open an issue in the repository

## 🔍 Troubleshooting

### Common Issues

**Installation Problems**:
```bash
# Update pip first
pip install --upgrade pip

# Install dependencies individually if needed
pip install gymnasium gym-anytrading stable-baselines3
```

**Memory Issues During Optimization**:
- Reduce `N_TRIALS` in Optuna section
- Close other applications to free RAM
- Consider running optimization in smaller batches

**Plotting Issues**:
```bash
# Install/update matplotlib
pip install --upgrade matplotlib

# If using Jupyter, ensure plots display inline
%matplotlib inline
```

**QuantStats Errors**:
- Ensure sufficient data points (>30 recommended)
- Check for NaN values in returns series
- Update QuantStats to latest version

---

**Remember**: This is an educational project designed to demonstrate reinforcement learning concepts. Always conduct thorough research and consult professionals before making any investment decisions.
