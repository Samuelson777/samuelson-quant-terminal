# Samuelson Quant | Institutional Terminal

**By** : SAMUELSON G

**Samuelson Quant** is a high-performance, browser-based quantitative investment and equity tracking dashboard. Designed with a zero-dependency front-end architecture, it bridges single-page client usability with institutional-grade risk modeling. The terminal delivers real-time portfolio telemetry, stochastic asset price simulations, and parametric risk calculations without main-thread latency.

## 🚀 Key Features

### 1. Stochastic Engine & Risk Analytics

* **Geometric Brownian Motion (GBM):** Live simulation of asset paths utilizing asynchronous `requestAnimationFrame` batching to prevent UI blocking.
* *Asset trajectory model:* $dS_t = \mu S_t dt + \sigma S_t dW_t$


* **Parametric Value-at-Risk (VaR):** Real-time evaluation of maximum expected drawdown at a 99% confidence interval.
* **Performance Ratios:** Continuous tracking of portfolio-level Sharpe and Sortino ratios against a dynamic risk-free rate.
* **Macro Stress Testing:** One-click simulation of historical macroeconomic shocks (e.g., 20% systemic equity corrections, +150 bps interest rate hikes, and 2x volatility regimes).

### 2. Live Telemetry & API Architecture

* **Brokerage Integrations:** Built-in console configurations for routing data from **Zerodha Kite Connect** (Equities/ETFs) and **INDmoney** (Mutual Funds).
* **Connection Management:** Granular control over webhook status handshakes, live ping verification loops, and OAuth token regeneration.
* **Event Logging:** Real-time terminal output mapping API latency, socket states, and packet verification.

### 3. Execution Environment

* **Real-Time Ledger:** Sortable, auto-updating equity ledger tracking Last Traded Price (LTP), drift ($\mu$), unrealized P&L, and weighted beta ($\beta$).
* **Dynamic UI/UX:** CSS-variable driven Dark/Light mode, fully responsive grid layouts, and hardware-accelerated transitions.

## 🛠 Tech Stack

* **Core:** Vanilla JavaScript (ES6+), HTML5, CSS3
* **Data Visualization:** Chart.js
* **Iconography:** Phosphor Icons
* **Architecture:** Zero-build-step, IIFE-scoped execution engine

## 📦 Installation & Usage

Because the terminal utilizes a client-side execution loop, deployment requires zero build steps or package managers.

1. Clone the repository:
```bash
git clone https://github.com/Samuelson777/samuelson-quant-terminal.git

```


2. Navigate to the project directory:
```bash
cd samuelson-quant-terminal

```


3. Open `index.html` in any modern web browser.
* *Note: For WebSocket integrations and API CORS policies to function correctly in production, serve the file via a local HTTP server (e.g., Live Server, Nginx, or Python's `http.server`).*



## 🎯 Conclusion

The Samuelson Quant Institutional Terminal successfully decouples the presentation layer from the execution loop. By leveraging mathematical models natively within the browser runtime, the system operates as a highly resilient, standalone quantitative tracking station. It transforms standard static portfolio tracking into an active, simulation-ready environment that meets institutional standards for risk profiling and latency management.

## 🔮 Future Enhancements & Technical Roadmap

### Quantitative Risk & Portfolio Optimization

* **WebAssembly (Wasm) Core:** Port the stochastic GBM engine from JavaScript to Rust compiled to WebAssembly to compute 10,000+ parallel path simulations with sub-millisecond execution times.
* **Copula-Based Tail Dependency:** Upgrade correlation calculations from linear Pearson correlation to Gaussian/Clayton Copulas to capture joint tail risk during systemic market crashes.
* **Markowitz Efficient Frontier:** Implement automated portfolio rebalancing algorithms that generate mean-variance optimal weight allocations based on user-defined risk tolerance.
* **GARCH(1,1) Volatility Forecasting:** Replace static historical volatility ($\sigma$) with Generalized Autoregressive Conditional Heteroskedasticity modeling to dynamically capture volatility clustering.

### Infrastructure & Real-Time Data Pipeline

* **Backend Redis Proxy:** Build a dedicated Node.js/FastAPI proxy service backed by Redis Pub/Sub to aggregate and broadcast tick-level L2 market depth directly to connected frontend clients.
* **FIX Protocol Engine:** Integrate Financial Information eXchange (FIX) protocol messaging to support Direct Market Access (DMA) and automated algorithmic order routing.
* **Automated Token Rotation:** Implement secure background cron tasks to refresh and exchange OAuth access tokens without interrupting active telemetry loops.

### Data Storage & Security

* **Time-Series DB Integration:** Connect to TimescaleDB or InfluxDB to persist tick-level data and intra-day snapshot portfolios for multi-year strategy backtesting.
* **HSM Key Management:** Encrypt and isolate API secrets using AWS KMS or HashiCorp Vault to prevent credential exposure.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/Samuelson777/samuelson-quant-terminal/blob/main/LICENSE) file for details.

---

*Copyright © 2026 Samuelson G. All Rights Reserved.*
