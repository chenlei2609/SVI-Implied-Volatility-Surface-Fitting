# SPX implied volatility smiles with SVI

Does penalizing day-to-day changes in model parameters make the fitted volatility smile more stable? This study compares independent daily fits of the Stochastic Volatility Inspired (SVI) model with a ridge penalty that anchors each fit to the previous successful calibration.

[Analysis notebook](notebook/SVI_Volatility_Fitting.ipynb) · [Figures](outputs/figures/) · [Results tables](outputs/tables/)

## Results

Across 103 trading days from 2 January to 1 June 2026, ridge reduced mean daily implied volatility (IV) RMSE by **2.56%**. The effect on stability depended on how movement was measured.

| Daily metric, averaged over the sample | Baseline | Ridge (λ = 0.0005) | Relative change |
| --- | ---: | ---: | ---: |
| IV calibration RMSE | 0.4722 | 0.4601 | −2.56% |
| Mean absolute smile movement (L1) | 0.2670 | 0.2717 | +1.74% |
| Root mean square smile movement (L2) | 0.2924 | 0.2846 | −2.68% |

All metric values are in IV percentage points. Movement compares consecutive fitted smiles at 201 equally spaced log-moneyness points within the range shared by all dates. L2 gives larger changes more weight, which helps explain why it can fall even as L1 rises.

### Fit on selected dates

![Observed SPX implied volatility and fitted baseline and ridge SVI smiles on selected dates](outputs/figures/representative_fitted_iv.png)

### Parameter stability over time

![Daily baseline and ridge estimates for all five SVI parameters, shown at full and zoomed scales](outputs/figures/parameter_paths_baseline_vs_ridge.png)

The left column shows extreme estimates, while the right highlights typical daily variation. Several parameter combinations can produce similar smiles, so the L1 and L2 measures above track changes in the fitted curves directly.

[Compare calibration errors by λ](outputs/tables/full_window_lambda_scores.csv) · [Compare smile movements by λ](outputs/tables/functional_stability_summary.csv)

## Method

The sample contains 19,875 out-of-the-money SPX option observations expiring on 18 December 2026. Each date provides one smile. Time to expiry declines as the sample progresses, so the plots show a single expiry through time rather than a cross-section of maturities.

1. **Prepare the data.** Use the December 2026 E-mini S&P 500 futures price (ESZ26) as the forward proxy $F$. Retain observations with $|\log(K/F)| \leq 5\sigma_{\mathrm{ATM}}\sqrt{T}$, where $K$ is strike and $T$ is time to expiry in years.
2. **Fit daily smiles.** Minimize mean squared error in total implied variance $w=\sigma^2 T$ using multistart L-BFGS-B. Ridge adds a penalty on squared parameter changes, scaled by each parameter’s sample standard deviation across baseline fits.
3. **Select the penalty.** Choose the positive λ with the lowest mean daily IV RMSE. Both the scaling estimates and the choice of λ use the full sample. The results measure in-sample fit and stability, with no out-of-sample evaluation.

## Reproduce the analysis

The [input CSVs](data/) are included. With Python 3.12 on macOS or Linux, run the following from the repository root.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r REQUIREMENT.txt
jupyter notebook notebook/SVI_Volatility_Fitting.ipynb
```

Run all cells in order. The notebook writes new figures and tables to `results/`, leaving the [published outputs](outputs/) intact.

The [dependency file](REQUIREMENT.txt) targets Python 3.12.3, while the [published environment](outputs/tables/environment.csv) records Python 3.9.6 and different package versions. Numerical results may vary across environments.
