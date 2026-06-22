# CompoundLab

> Advanced Trading & Investing Growth Simulator

CompoundLab adalah simulator finansial interaktif yang dirancang untuk membantu trader dan investor memvisualisasikan pertumbuhan modal melalui simulasi matematis berbasis compound growth, risk management, expectancy, dan long-term investing.

Aplikasi ini menggabungkan **Trading Simulator** dan **Investing Simulator** dalam satu dashboard modern yang cepat, ringan, dan mudah digunakan.

---

## ✨ Features

### 📈 Trading Simulator

Simulasikan pertumbuhan akun trading berdasarkan parameter yang dapat disesuaikan.

#### Features

- Win Rate Analysis
- Risk per Trade Calculator
- Risk : Reward Configuration
- Entries per Day
- Expected Value (EV) Calculation
- Compound Growth Projection
- Monte Carlo Simulation (500 Runs)
- Equity Curve Visualization
- Daily Profit & Loss Analysis
- Drawdown Estimation
- Scenario Distribution

---

### 🏦 Investing Simulator

Proyeksikan pertumbuhan aset jangka panjang menggunakan compound interest dan Dollar Cost Averaging (DCA).

#### Features

- Initial Capital Projection
- Monthly DCA Contribution
- Compound Interest Simulation
- Monthly / Yearly Compounding
- Adjustable Annual Return
- Multi-Year Growth Projection
- Scenario Comparison
  - Pessimistic
  - Realistic
  - Optimistic
- Annual Breakdown Table

---

## 🖥 Screens

### Mode Selection

Pilih simulator yang ingin digunakan:

- Trading Simulator
- Investing Simulator

---

### Trading Dashboard

Menampilkan:

- Final Balance
- Net Profit
- Return on Capital (ROC)
- Maximum Drawdown
- Equity Curve
- Monte Carlo Distribution
- Periodic Performance Breakdown

---

### Investing Dashboard

Menampilkan:

- Future Portfolio Value
- Total Profit
- Return on Capital
- Total DCA Contributions
- Growth Projection
- Scenario Analysis
- Annual Performance Breakdown

---

## 📊 Trading Formula

### Expectancy

```text
EV =
WR × (Risk × RR)
−
(1 − WR) × Risk
```

Where:

- WR = Win Rate
- RR = Risk : Reward Ratio

---

### Compound Growth

```text
Balance = Balance × (1 + EV)
```

---

### Return on Capital

```text
ROC =
((Final Balance / Initial Balance) − 1) × 100
```

---

## 💰 Investing Formula

### Compound Interest

```text
FV = PV × (1 + r)^n
```

Where:

- FV = Future Value
- PV = Present Value
- r = Annual Return
- n = Investment Period

---

### Dollar Cost Averaging (DCA)

```text
Portfolio Value =
Initial Capital
+
Periodic Contributions
+
Compounded Growth
```

---

## 🎲 Monte Carlo Simulation

Trading Simulator menjalankan:

```text
500 Random Simulations
```

untuk memberikan gambaran distribusi hasil yang lebih realistis dibandingkan hanya menggunakan expected value.

Output yang dihasilkan:

- Worst Case Scenario
- Average Scenario
- Best Case Scenario
- Probability Distribution Histogram

---

## 🛠 Technology Stack

### Frontend

- HTML5
- CSS3
- Vanilla JavaScript

### Charts & Visualization

- Chart.js

### Design

- Custom Dark Theme
- Responsive Layout
- Modern Dashboard UI
- Trading Theme
- Investing Theme

---

## 🚀 Getting Started

### Clone Repository

```bash
git clone https://github.com/yourusername/compoundlab.git
```

### Open Project

```bash
cd compoundlab
```

Kemudian buka file:

```bash
index.html
```

langsung melalui browser.

Tidak memerlukan backend maupun proses build.

---

## ⚠ Disclaimer

CompoundLab merupakan alat simulasi dan edukasi.

Perhitungan yang ditampilkan:

- Tidak menjamin hasil nyata.
- Tidak mempertimbangkan psikologi trading.
- Tidak memperhitungkan slippage.
- Tidak memperhitungkan spread.
- Tidak memperhitungkan komisi broker.
- Tidak memperhitungkan perubahan kondisi pasar.

Gunakan hanya sebagai alat analisis dan pembelajaran.

**This is not financial advice.**

---

## 🔮 Future Roadmap

### Trading

- Risk of Ruin Calculator
- Kelly Criterion Calculator
- Position Size Calculator
- Prop Firm Evaluation Simulator
- Futures Margin Calculator

### Investing

- Inflation Adjustment
- Dividend Reinvestment Simulator
- FIRE Calculator
- Retirement Projection
- ETF Portfolio Modeling

### General

- Save & Load Scenarios
- PDF Export
- Scenario Comparison
- Mobile Version
- Progressive Web App (PWA)
- Cloud Synchronization

---

## 📄 License

MIT License

---

# CompoundLab

**Visualize Growth. Understand Risk. Build Conviction.**
