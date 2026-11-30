# PHBS ASP 2023 — Homework and Project

Coursework and group project code for PHBS ASP 2023.

## Repository layout

```
.
├── Homework2/                  # Homework 2: basket/spread option pricing
│   ├── TestCode_BasketSpread.ipynb
│   └── option_models/
│       └── basket.py
├── Homework3/                  # Homework 3: SABR model
│   ├── TestCode_SABR.ipynb
│   └── option_models/
│       ├── __init__.py
│       └── sabr.py
└── Project/                    # Group project: variance swap / variance option pricing
    └── pre0419/
        ├── pre0419.ipynb
        └── laplace_variance/
            ├── class_def.py    # Model definitions (Heston, 3/2)
            ├── simulation.py   # Monte Carlo simulation
            ├── transform.py    # Laplace transform
            ├── plot.py         # Plotting
            ├── wang.py         # Implementation by wangyutengsam2001
            └── shen.py         # Implementation by mshenn
```

## Homework

- **Homework2**: basket/spread option pricing with Monte Carlo and control variates, compared against the analytic solution under the normal model.
- **Homework3**: SABR stochastic volatility model, including the implied-volatility approximation and calibration.

## Project

The group project studies the pricing of **variance swaps and variance options**:

- defines the Heston and 3/2 stochastic volatility models and their characteristic functions;
- prices variance options via the Laplace transform and numerical inversion;
- validates the analytic/semi-analytic results with Monte Carlo simulation.

The project was completed jointly: `wang.py` and `shen.py` are the two members' individual implementations, while `class_def.py`, `simulation.py`, and `transform.py` are the consolidated shared modules. The original collaborative repository is [mshenn/PHBS_ASP_2023](https://github.com/mshenn/PHBS_ASP_2023).

## Environment

Python 3.10+, with:

```bash
pip install numpy scipy matplotlib pyfeng jupyter
```

Run:

```bash
jupyter notebook
```

then open the relevant `.ipynb` file.

## Notes

- The code is for course use only.
- Local paths, random seeds, and dependency versions in the notebooks may differ from your environment.