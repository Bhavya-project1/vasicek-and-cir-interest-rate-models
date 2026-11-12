# Short-Rate Modelling: Vasicek and Cox–Ingersoll–Ross (CIR)

An Excel-based fixed-income project studying two classical one-factor short-rate models: the **Vasicek model** and the **Cox–Ingersoll–Ross (CIR) model**.

Both models describe the evolution of a short-term interest rate using mean reversion and stochastic shocks, but differ in how instantaneous volatility depends on the prevailing rate level.

## Model Frameworks

### Vasicek

`dr_t = a(b-r_t)dt + σdW_t`

The Vasicek model uses constant absolute volatility and mean reversion toward long-run level `b`. It permits negative short rates.

### Cox–Ingersoll–Ross (CIR)

`dr_t = a(b-r_t)dt + σ√r_t dW_t`

The CIR model uses square-root diffusion, so instantaneous volatility depends on the rate level. Under the standard parameter restriction `2ab ≥ σ²`, the process remains strictly positive when started positive.

## Repository Contents

- `Vasicek-CIR-Model.xlsx` — spreadsheet implementation.

## How to Use

1. Download and open the workbook in Microsoft Excel.
2. Inspect model parameters and initial-rate assumptions.
3. Review the calculations or simulated rate paths.
4. Change designated inputs to explore mean reversion, long-run level, and volatility.
5. Compare the behaviour of the two specifications.

## Concepts

Stochastic differential equations · Mean-reverting processes · Short-rate dynamics · State-dependent diffusion · Interest-rate simulation

## Limitations

These are stylised one-factor models. They do not automatically reproduce the full market yield curve or capture all observed term-structure dynamics. Calibration, discretisation, positivity, and model fit matter before use in valuation or risk management.

## Disclaimer

Educational stochastic interest-rate modelling only. Not investment advice.
