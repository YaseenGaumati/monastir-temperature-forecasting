# Multi-Horizon Daily Air Temperature Forecasting (Monastir, Tunisia)

Code for the paper:

> Gaumati, Y. & Boussaid, L. *Multi-Horizon Daily Air Temperature Forecasting with Machine Learning: Temporal and Spatial Generalisation in Tunisia.* Submitted to *Studies in Informatics and Control*.

It extends our conference paper:

> Gaumati, Y. & Boussaid, L. (2026) Time Series Data Preprocessing and Comparative Machine Learning Study for Temperature Prediction Using Meteorological Data. In: *2026 International Conference on Control, Automation and Diagnosis (ICCAD)*. IEEE. pp. 1-6. doi: [10.1109/ICCAD69956.2026.11643019](https://doi.org/10.1109/ICCAD69956.2026.11643019)

## What the notebook does

`Monastir_Unified_Paper_Notebook.ipynb` runs the full study and regenerates every table and figure of the paper:

1. Quality control of the daily station data (values that fail the checks are set to missing, never interpolated).
2. Forecast samples: 7-day input window, 9 channels, target = daily mean temperature (T<sub>min</sub> + T<sub>max</sub>)/2 at horizons of 1, 3 and 7 days.
3. Chronological split by target date: training 1986–2011, validation 2012–2014, test 2015–2017.
4. Eight methods: persistence, climatology, ridge regression, random forest, XGBoost, LSTM, GRU and 1D-CNN (five seeds for each network).
5. Diebold–Mariano tests (with the Harvey–Leybourne–Newbold correction) and a moving-block bootstrap.
6. Shapley values for XGBoost and 90% split conformal prediction intervals.
7. External validation with frozen models on August 2024 – August 2025 data from Monastir, Enfidha, Kairouan, Nabeul and Sfax.
8. Walk-forward evaluation, input ablation and inference time.

## Data

The daily station data were provided by the Tunisian National Institute of Meteorology (INM) and are not included in this repository. They can be requested from INM. The notebook expects two files in the same folder:

- `Monastir_Meteorological_Clean_FINAL_1986_2017.xlsx` (sheet `Clean_Dataset`)
- `2024-2025.xlsx` (sheet `Feuil1`)

## How to run

```bash
pip install -r requirements.txt
jupyter lab Monastir_Unified_Paper_Notebook.ipynb
```

The full run uses `QUICK = False` (the default); set `QUICK = True` for a fast test. Results are written to `outputs/` (tables, figures, `ALL_RESULTS.xlsx`).

## Contact

Yaseen Gaumati, LARATSI Laboratory, National Engineering School of Monastir (ENIM), University of Monastir: yaseen.gaumati@enim.u-monastir.tn
