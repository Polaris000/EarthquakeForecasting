# Earthquake Forecasting

Probabilistic inter-event time modeling for major seismic activity across the Himalayan belt and adjacent regions. Declusters historical earthquake catalogs into independent mainshock events and benchmarks candidate renewal distributions fitted via **Maximum Likelihood Estimation (MLE)** and **Method of Moments (MoM)** using the Akaike Information Criterion (AIC) and Kolmogorov–Smirnov (KS) goodness-of-fit tests.

![Seismic region map](assets/map.png)

## Methodology

1. **Catalog ingestion (`rawdata.csv`):** Loads 86 historical Himalayan seismic events with timestamps, coordinates, and magnitudes.
2. **Spatio-temporal declustering (`Earthquakes_v2.ipynb`):** Removes dependent foreshocks and aftershocks using spatial-temporal distance windows to isolate **73 independent (i.i.d.) mainshock events** (**72 inter-event intervals** in days).
3. **Distribution fitting:** Fits Exponential, Gamma, Weibull, Lognormal, and Normal distributions via both MLE and MoM.
4. **Model selection:** Evaluates goodness-of-fit and parsimony using AIC and KS tests.

## Summary of Results

| Distribution | Top MLE Parameters | AIC Standing | KS Test Standing |
| --- | --- | --- | --- |
| **Gamma** | `α = 0.8906, θ = 635.324` | Close 2nd (`+1.3` vs. Exponential) | **Best fit** |
| **Exponential** | `β = 565.93` | **Best fit** *(1-parameter parsimony)* | Passed |
| **Weibull** | `k = 0.9328, λ = 548.354` | Evaluated | Close 2nd (`+0.013` KS stat vs. Gamma) |
| **Lognormal** | — | Evaluated | Passed (MLE); **failed** under MoM |

Key takeaways:
- **MLE consistently outperformed MoM** across the candidate families.
- **Gamma** and **Weibull** achieve the strongest empirical CDF fit under the KS test, while **Exponential** (a special case of Gamma with `α = 1`) edges out Gamma by `1.3` AIC units due to AIC's penalty for the additional parameter.
- **Lognormal (MoM)** is the only fitted model rejected by the KS goodness-of-fit test.

![Gamma distribution fit](Results/gamma.jpeg)

## Repository Contents

```text
.
├── Earthquakes_v2.ipynb          # Catalog parsing, spatio-temporal declustering, and inter-event extraction
├── rawdata.csv                   # Regional seismic event catalog
├── Earthquake_Forecasting.pdf    # Full project report
├── AIC_and_KS_test.pdf           # Detailed AIC and Kolmogorov–Smirnov test comparisons
├── Fitting distributions.docx.pdf# Distribution fitting derivation and notes
├── Results/                      # MLE vs. MoM fit plots and ParameterEstimationresults.pdf
├── Spatio-Temporal Filtering/    # PDF and CDF plots for all candidate distributions
└── assets/                       # Regional seismic map
```

## Contributors

Aniruddha Jayant Karajgi · Ankit Sonthalia · Jatin Singh · Meet Kanani · Nayan Khanna · Rahul Jha · Rohit K Bharadwaj · Subham Kumar Dash

## License

[MIT](LICENSE)
