# QFC2025_Volatility

## Overview

This project is a quantitative research study on implied volatility surfaces and market-implied risk using European index options.
The objective is to extract, model, and interpret the information embedded in option prices regarding:
- volatility smiles and skew
- maturity-dependent risk pricing
- market-implied probability distributions
- volatility risk premia
- SVI and cubic spline implementation

The project emphasizes arbitrage-consistent modeling, numerical stability, and economic interpretability, following methodologies used in professional derivatives research.

## Research Objectives

The core objectives of this project are:

1. Implied Volatility Smile Analysis
- Extract Black–Scholes implied volatilities from market option prices
- Study the shape and asymmetry of volatility smiles across strikes
- Identify skew and tail behavior implied by the options market

2. Arbitrage-Consistent Smile Modeling
- Fit the raw SVI (Stochastic Volatility Inspired) parameterization to implied volatility data
- Smooth noisy market quotes while preserving no-arbitrage structure
- Obtain stable extrapolation of implied variance in the wings

3. Cross-Maturity Volatility Surface Analysis
- Calibrate SVI independently across expiries
- Study the evolution of smile parameters with time to maturity
- Transform raw SVI parameters into Jump-Wing (SVI-JW) parameters to obtain:
ATM variance
skew
left and right wing slopes
minimum variance

4. Volatility Risk Premium (VRP)
- Compare implied volatility to realized volatility computed from historical returns
- Study the compensation demanded by the market for bearing volatility risk
- Analyze periods of volatility overpricing and underpricing


## Methodology

1. Data
- European index options (e.g., NIFTY / SPX)
- Exchange-provided option chains and historical price data
- Only out-of-the-money options are retained to isolate volatility information

2. Forward Price Estimation
The forward price is inferred using put–call parity
This avoids explicit modeling of interest rates and dividends and ensures consistency with observed option prices.

3. Implied Volatility Extraction
- Black–Scholes pricing model
- Implied volatility solved numerically using root-finding
- Ensures robustness against noisy or ill-conditioned option quotes

4. SVI Calibration

5. Numerical Interpolation
To enable stable numerical differentiation of option prices, cubic spline interpolation is applied to the smooth option price curves generated from the calibrated SVI model. This step ensures continuity of first and second derivatives and does not replace the parametric volatility modeling. The spline is used purely as a numerical device to recover the risk-neutral density via the Breeden–Litzenberger identity.

6.  SVI → Jump-Wing Transformation
- Raw SVI parameters are transformed into SVI-JW parameters, which provide:
- direct interpretability
- easier comparison across maturities
- insight into skew and tail risk dynamics

7. Risk Neutral Density Recovery

## Research Implication
This study allows investigation of:
- How downside vs upside risk is priced by the market
- Whether skew steepens or flattens with maturity
- How tail probabilities evolve across time horizons
- When implied volatility systematically exceeds realized volatility
- Such insights are relevant to:
volatility trading strategies
risk management
option pricing research
market stress diagnostics

## Future Direction
The final objective of this research project is to transition the validated analytical pipeline into an interactive Streamlit-based portal. Such a portal would enable users to explore implied volatility smiles, risk-neutral densities, and volatility risk premia across maturities in an intuitive and reproducible manner. The current focus on rigorous modeling, numerical stability, and interpretability is intended to ensure that any future deployment rests on a robust and well-tested research foundation rather than ad-hoc visualization.