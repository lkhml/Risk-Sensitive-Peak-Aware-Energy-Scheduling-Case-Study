# Risk-Sensitive Peak-Aware Energy Scheduling — Case Study

Companion code for the paper

> **Risk-Sensitive Learning-Augmented Algorithms for Peak-Aware Energy Scheduling**
> ACM e-Energy 2026

The case study evaluates Algorithm 2 from the paper against two baselines on
real NYC electricity demand, wind generation, and spot-price data across four
renewable penetration levels (20 %, 40 %, 60 %, 80 %).

---

## Repository Layout

```
.
├── data/
│   ├── NEWYORK.csv          # NYC electricity demand (kW, 5-min resolution), taken from https://github.com/russell-lee/peak-aware-learning
│   ├── wind.csv             # Wind generation index (5-min, arbitrary units), taken from https://github.com/russell-lee/peak-aware-learning
│   ├── APR.csv              # Day-ahead spot price ($/MWh, 5-min resolution), taken from https://github.com/russell-lee/peak-aware-learning
│   └── cdf_data/            # Precomputed CDF tables for the Theorem 4.1 baseline
│       └── cdf_table_*.csv  # One file per distinct minimum price level P_e
│
├── 01_data_preprocessing.ipynb   # Data loading, scaling, and exploratory plot
├── 02_simulation.ipynb           # Algorithm implementation
├── 03_results_visualization.ipynb # CDF and CVaR figures (paper figures)
├── solve_dde.nb # Solves DDE from Theorem 4.1 to create cdf_data
│
└── README.md
```

---

## Notebooks

Run the notebooks in order.

### `01_data_preprocessing.ipynb`
Loads the three raw datasets, applies unit conversions, produces the
demand-vs-renewable exploratory figure, and exports `preprocessed_data.npy`
(net-demand and clipped price arrays for each penetration scenario).

### `02_simulation.ipynb`
Implements Algorithm 2, the *rOnMLEng* baseline, and the
Theorem 4.1 online-algorithm baseline.  Runs 1'000 iterations
per penetration scenario and saves
`alg_costs_*.npy`, `exp_costs_*.npy`, `online_costs_*.npy`.

### `03_results_visualization.ipynb`
Loads the saved cost arrays and reproduces the two paper figures:
- **Figure 1** — Empirical CDF of the competitive ratio (20 % and 80 % penetration)
- **Figure 2** — CVaR_α of the competitive ratio across all four penetration levels

---

## Algorithms

| Algorithm | Description |
|-----------|-------------|
| **Algorithm 2 ** | CVaR-aware randomised threshold scheduling. Draws the threshold from a risk-sensitive distribution parameterised by δ ∈ {0.80, 0.85, 0.90, 0.95}. |
| **rOnMLEng** |  baseline (learning-augmented, without risk awareness). |
| **Theorem 4.1 online** | Optimal online algorithm whose threshold distribution is obtained from a precomputed CDF table (see below). |

---

## Precomputed CDF Tables (`data/cdf_data/`)

The Theorem 4.1 baseline draws its random threshold from the *optimal*
online threshold distribution. Computing this distribution analytically
requires solving a Delay Differential Equation (DDE) from the paper.

The simulation notebook loads the appropriate table via
`np.loadtxt(f"data/cdf_data/cdf_table_{P_e:.5f}.csv", delimiter=",")` and
inverts it to sample thresholds at runtime.

---
