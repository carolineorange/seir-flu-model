# SEIR Model of Influenza Spread

A continuous-time SEIR (susceptible, exposed, infectious, recovered) model of flu spread, solved numerically and fitted to CDC surveillance data. Individual project by Caroline Orange for ISYE 6644 (Simulation), Georgia Tech, Fall 2024.

## What it covers

- Solves the SEIR differential equations with SciPy's `odeint`
- Sweeps transmission, incubation and recovery rates to find the largest and smallest outbreaks
- Compares a population of 1,000,000 with a population of 100
- Fits the model to weekly positive flu tests from 2022-2023 with `curve_fit`

The fitted transmission rate landed at the upper bound allowed in the optimizer, so treat the fitted parameters as illustrative.

## Running it

1. `pip install -r requirements.txt`
2. Download the 2022-2023 clinical laboratory data from CDC FluView Interactive.
3. Save it as `data/WHO_NREVSS_Clinical_Labs.csv`, then run `seir_flu_model.ipynb`.

The saved results peak at a few hundred positive tests a week, far below national totals, so the original download probably covered a single state or region. Which one was not recorded, so your fitted values may differ.
