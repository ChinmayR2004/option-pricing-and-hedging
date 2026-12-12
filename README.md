# Option Pricing & Hedging Using Black–Scholes and Monte Carlo

A quantitative finance project exploring analytical option pricing, stochastic simulation, Monte Carlo methods, option Greeks, and dynamic delta hedging. The project implements and evaluates these techniques using Python, with particular attention to numerical accuracy, hedging performance, and volatility model risk.

## Project Overview

This project studies the pricing and hedging of European call and put options under the Black–Scholes framework. It combines analytical solutions with simulation-based methods to examine how option values are estimated and how dynamic hedging performs under different market conditions.

The implementation progresses from theoretical option pricing to numerical simulation, Greek estimation, hedging strategies, and model-risk analysis.

## Key Features

- **Black–Scholes Option Pricing:** Analytical valuation of European call and put options, including put-call parity and no-arbitrage checks.
- **Option Greeks:** Calculation of Delta, Gamma, Theta, Vega, and Rho, with numerical finite-difference validation.
- **Geometric Brownian Motion:** Simulation of stock price paths under risk-neutral and real-world assumptions.
- **Monte Carlo Pricing:** Standard Monte Carlo, antithetic variates, and control variates, with standard error and convergence analysis.
- **Monte Carlo Greeks:** Estimation using Pathwise and Likelihood Ratio methods, alongside finite-difference comparisons.
- **Dynamic Delta Hedging:** Simulation of call and put hedging strategies under quarterly, monthly, weekly, and daily rebalancing schedules.
- **Transaction Cost Analysis:** Evaluation of how rebalancing frequency affects cumulative trading costs and hedging performance.
- **Advanced Hedging Analysis:** Distributional analysis of hedging errors, risk measures, and stress testing.
- **Volatility Misspecification:** Examination of how differences between assumed and realized volatility affect option pricing and hedging outcomes.

## Model Configuration

The baseline simulation uses the following parameters:

| Parameter | Value |
|---|---:|
| Initial stock price (S₀) | $100 |
| Strike price (K) | $100 |
| Time to maturity (T) | 1 year |
| Risk-free interest rate (r) | 5% |
| Dividend yield (q) | 1% |
| Volatility (σ) | 20% |
| Monte Carlo paths | 100,000 for pricing |
| Hedging paths | 10,000 |
| Trading days per year | 252 |

The stock price is modeled using Geometric Brownian Motion. Unless otherwise specified, option pricing and hedging calculations use the Black–Scholes framework with continuous dividend yield.

## Methodology and Results

### 1. Black–Scholes Pricing

The analytical Black–Scholes model provides the benchmark for evaluating simulation-based option prices.

| Option | Black–Scholes Price |
|---|---:|
| European Call | $9.8263 |
| European Put | $5.9443 |

Put-call parity, no-arbitrage bounds, and option boundary conditions were tested.

### 2. Option Greeks

The baseline analytical Greeks are:

| Greek | Call | Put |
|---|---:|---:|
| Delta | 0.611763 | -0.378287 |
| Gamma | 0.018880 | 0.018880 |
| Theta | -5.731667 | -1.965570 |
| Vega | 37.759294 | 37.759294 |
| Rho | 51.350012 | -43.772930 |

Finite-difference calculations were used to validate the analytical sensitivities.

### 3. Monte Carlo Option Pricing

Monte Carlo estimates were compared against analytical Black–Scholes values.

| Method | Call Estimate | Put Estimate |
|---|---:|---:|
| Standard Monte Carlo | 9.7984 | 5.9844 |
| Antithetic Variates | 9.8418 | 5.9493 |
| Control Variates | 9.8430 | 5.9609 |
| Black–Scholes Benchmark | 9.8263 | 5.9443 |

Variance reduction techniques improved estimation precision compared with standard Monte Carlo simulation. The analytical benchmark fell within the 95% confidence intervals of the standard Monte Carlo estimates.

### 4. Dynamic Delta Hedging

The project evaluates hedging errors across different rebalancing frequencies. The following results represent the baseline simulation **without transaction costs**.

| Option | Rebalancing | MAE | RMSE |
|---|---|---:|---:|
| Call | Quarterly | 2.4570 | 3.1904 |
| Call | Monthly | 1.4331 | 1.8883 |
| Call | Weekly | 0.7231 | 0.9592 |
| Call | Daily | 0.3255 | 0.4364 |
| Put | Quarterly | 2.4551 | 3.1880 |
| Put | Monthly | 1.4326 | 1.8878 |
| Put | Weekly | 0.7231 | 0.9592 |
| Put | Daily | 0.3255 | 0.4364 |

The results show that more frequent rebalancing reduces hedging error in the baseline simulation. However, more frequent trading also increases transaction costs, creating a practical trade-off between hedging accuracy and implementation costs.

### 5. Volatility Misspecification and Model Risk

The project examines the impact of using an assumed volatility that differs from the volatility driving the simulated stock price paths.

Actual and assumed volatility levels of 15%, 20%, 25%, and 30% are evaluated across multiple option types and rebalancing frequencies.

The analysis highlights how volatility estimation errors affect initial option valuation, hedge ratios, and terminal hedging performance. It also demonstrates why a theoretically correct hedging strategy can produce substantial errors when its underlying model assumptions are inaccurate.

## Project Visualizations

### Geometric Brownian Motion

Simulated stock price paths illustrating the stochastic evolution of asset prices.

![GBM Stock Price Paths](images/gbm_paths.png)

### Monte Carlo Convergence

Convergence of Monte Carlo option price estimates toward the analytical benchmark.

![Monte Carlo Convergence](images/mc_convergence.png)

### Hedging Performance

Comparison of hedging errors under different rebalancing frequencies.

![Hedging Frequency](images/hedging_frequency.png)

### Hedging Error Distribution

Distribution of terminal hedging errors across simulated paths.

![Hedging Error Distribution](images/hedging_error_distribution.png)

### Volatility Misspecification

Impact of differences between assumed and actual volatility on hedging performance.

![Volatility Misspecification Heatmap](images/volatility_heatmap.png)

## Technologies Used

- **Python**
- NumPy
- Pandas
- SciPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Repository Structure

```text
option-pricing-and-hedging/
│
├── Option_Pricing_&_Hedging_using_Black_Scholes_and_Monte_Carlo.ipynb
│
├── images/
│   ├── gbm_paths.png
│   ├── hedging_error_distribution.png
│   ├── hedging_frequency.png
│   ├── mc_convergence.png
│   └── volatility_heatmap.png
│
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab or a local Jupyter environment.
3. Install any required dependencies that are not already available.
4. Run the notebook cells sequentially, from the beginning to the end, to reproduce the simulations, calculations, and visualizations.

## Key Takeaways

- Analytical Black–Scholes prices provide a useful benchmark for validating simulation-based pricing methods.
- Variance reduction techniques improve the precision of Monte Carlo estimates.
- More frequent delta rebalancing generally reduces hedging error in the absence of transaction costs.
- Transaction costs introduce a trade-off between hedging accuracy and trading frequency.
- Volatility misspecification can materially affect both initial option valuation and subsequent hedging performance.
- Simulation-based analysis provides a practical way to study the limitations of theoretical pricing and hedging models.

## Limitations

The analysis is conducted within a Black–Scholes and Geometric Brownian Motion framework. The baseline model assumes constant volatility, a constant risk-free rate, continuous trading in theory, and frictionless markets unless transaction costs are explicitly included.

Actual market conditions may involve stochastic volatility, jumps, liquidity constraints, discrete trading, and other effects not fully captured by this framework.

---

**Project Focus:** Quantitative Finance | Derivatives Pricing | Monte Carlo Simulation | Option Greeks | Dynamic Hedging | Model Risk
