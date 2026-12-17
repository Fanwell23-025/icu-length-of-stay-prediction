# Dynamic ICU Length-of-Stay Prediction

A machine-learning prototype that asks, every four hours for each ICU patient: will they leave the unit in the next 24 hours, and roughly how many hours are left?

**[See the results online](https://fanwell23-025.github.io/icu-length-of-stay-prediction/)** · **[Read the full notebook](https://fanwell23-025.github.io/icu-length-of-stay-prediction/notebook.html)**

![Three stays replayed hour by hour](docs/figures/96.png)

> **Student research prototype, not a clinical tool.** Built for CET313, 2026, with AI assistance. Nothing here is validated for use on real patients.

## Results on held-out patients

| Measure | Model | Baseline |
|---|---|---|
| ROC-AUC, leaves within 24 h (random forest) | **0.684** | 0.562 (hours-elapsed lookup) |
| Average precision | **0.562** | 0.399 (base rate) |
| Mean absolute error, hours left (gradient boosting) | **53.2 h** | 54.9 h (lookup) |

**The model missed its main target.** The goal set before modelling was a ROC-AUC of at least 0.75. It did beat both baselines, so vital signs and treatments add information beyond time elapsed, but not enough for real use. The hours estimate is barely better than the lookup.

The prediction does respond to change: in the 8 hours after a patient first needs a ventilator or vasopressor, the predicted chance of leaving falls by 0.18 on average.

## Method

- 2,520 ICU stays from 186 US hospitals, rebuilt as a snapshot every four hours using only what was known by then.
- Train and test sets are split **by patient**, so nobody appears in both.
- Four model families are compared with patient-grouped cross-validation. The test set never chooses the model.
- A leakage demonstration shows one careless feature lifting ROC-AUC from 0.686 to 0.959.
- Calibration, permutation importance and error analysis are in the notebook.

## Run it

1. Download the [eICU Collaborative Research Database Demo v2.0.1](https://physionet.org/content/eicu-crd-demo/2.0.1/) (open access) and unzip it to `data/eicu-crd-demo-2.0.1/`, so that `patient.csv.gz` sits directly in that folder.
2. `pip install -r requirements.txt`
3. `jupyter lab icu_length_of_stay.ipynb`, then run all cells. The models are trained and saved to `cache/`.

The patient data is not included in this repository.

## Limits

Death counts as leaving the unit. The data is from US hospitals in 2014-2015 and may not transfer elsewhere. The target is actual discharge, including time spent waiting for a ward bed, not medical readiness. The notebook covers these in full.

## Data credit

Johnson, A., Pollard, T., Badawi, O. and Raffa, J. (2021) *eICU Collaborative Research Database Demo* (version 2.0.1), PhysioNet. Pollard, T. et al. (2018) *Scientific Data*, 5, 180178. Available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/).
