# AutoGen-TradingSystem Wiki

Welcome to the **AutoGen-TradingSystem** wiki - a production-ready algorithmic trading platform built on Microsoft AutoGen 0.7.x framework.

## 🎯 Project Overview

AutoGen-TradingSystem combines validated pure-math MACD+RSI strategies with human-in-loop oversight for paper/live trading via Alpaca Markets.

**Core Philosophy**: Pure mathematical indicators + human decision making > complex AI sentiment analysis

## 📊 Current Status (October 2025)

### ✅ Production Ready

- **VoterAgent**: Validated 0.856 Sharpe ratio, 36.6% return (2024-2025)
- **main.py CLI**: Fully functional command-line interface
- **Alpaca Integration**: Paper trading operational, live trading ready
- **Position Management**: Real-time tracking with broker-as-truth reconciliation
- **Trading Cycle**: Cost-efficient daily routines (90% fewer API calls)

### 🚧 In Development

- **Multi-Agent System**: Scanner, Risk, Executor, Orchestrator agents
- **Human-in-Loop CLI**: Trade approval interface (Issue #308)
- **Event Bus**: Agent communication infrastructure

## 🚀 Quick Start

### Installation

```bash
# Clone repository
git clone https://github.com/iAmGiG/AutoGen-TradingSystem.git
cd AutoGen-TradingSystem

# Create environment
conda create -n trading python=3.10
conda activate trading
pip install -e .
```

### Configuration

Create `config/config.json`:

```json
{
  "POLYGON_IO": "your_key_here",
  "ALPHA_VANTAGE_KEY": "your_key_here",
  "ALPACA_PAPER_API_KEY": "your_key_here",
  "ALPACA_PAPER_SECRET": "your_key_here",
  "ALPACA_ENDPOINT": "https://paper-api.alpaca.markets/v2"
}
```

### First Trade

```bash
# Test VoterAgent
python main.py test-voter

# Check positions
python main.py check-positions

# Run trading cycle
python main.py paper-trade SPY
```

## 📚 Wiki Pages

### Getting Started
- **[Installation Guide](Installation-Guide)** - Setup and dependencies
- **[Configuration](Configuration)** - API keys and settings
- **[Quick Start Tutorial](Quick-Start-Tutorial)** - Your first trade

### Core Concepts
- **[VoterAgent Strategy](VoterAgent-Strategy)** - MACD+RSI voting system
- **[Trading Architecture](Trading-Architecture)** - System design
- **[Human-in-Loop Design](Human-in-Loop-Design)** - Decision oversight

### User Guides
- **[Using main.py CLI](Using-main.py-CLI)** - Command reference
- **[Paper Trading](Paper-Trading)** - Safe testing environment
- **[Position Management](Position-Management)** - Tracking and reconciliation
- **[Risk Management](Risk-Management)** - Stop-loss and position sizing

### Developer Guides
- **[Agent Development](Agent-Development)** - Creating new agents
- **[Contributing](Contributing)** - Development workflow
- **[Testing](Testing)** - Validation and QA

## 🎓 Key Features

### Validated Performance

- **Sharpe Ratio**: 0.856 (excellent risk-adjusted returns)
- **Total Return**: 36.6% (2024-2025 validation period)
- **Win Rate**: 51.4%
- **Max Drawdown**: -10.10%
- **Strategy**: Pure MACD(13/34/8) + RSI(14/30/70) - NO LLM calls

### Cost-Efficient Architecture

- **90% fewer API calls** vs reactive trading systems
- **Intelligent caching** with 85%+ hit rate
- **Batch operations** minimize rate limiting
- **GTC orders** reduce monitoring overhead

### Production-Grade Infrastructure

- **Broker-as-truth** reconciliation prevents state drift
- **Position tracking** across system restarts
- **Order lifecycle** management (bracket, stop, trailing)
- **Market hours** awareness and handling

## 🔗 External Resources

- **[GitHub Repository](https://github.com/iAmGiG/AutoGen-TradingSystem)**
- **[Issue Tracker](https://github.com/iAmGiG/AutoGen-TradingSystem/issues)**
- **[Microsoft AutoGen Docs](https://microsoft.github.io/autogen/)**
- **[Alpaca Markets API](https://alpaca.markets/docs/)**

## 📞 Support

- **GitHub Issues**: Primary support channel
- **Documentation**: See `/docs` directory in repo
- **Wiki**: This wiki for guides and tutorials

---

*Last Updated: October 2025*
*Status: VoterAgent Production-Ready | main.py Functional*
