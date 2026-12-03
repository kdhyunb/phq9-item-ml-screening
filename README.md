# Item-level machine learning for PHQ-9 depression screening

Analysis code for a study that compares machine learning models built on the nine PHQ-9 item responses with
conventional PHQ-9 scoring (the total score and its cut-off of 10) for identifying current physician-diagnosed
depression in the Korea National Health and Nutrition Examination Survey (KNHANES 2014, 2016, 2018 and 2020), with
external validation in the Brazilian National Health Survey (2013 and 2019) and a Japanese online panel.

The paper is under review; the citation will be added here when it is published.

## Contents

| File | What it is |
|---|---|
| `phq9_ml_screening.ipynb` | The whole analysis in one notebook: preprocessing, nested cross-validation, inference, sensitivity analyses, external validation and figures |
| `model/item_lr_weights.csv` | Coefficients of the final item-level logistic regression (see "Applying the weighted score") |
| `requirements.txt` | Python packages |

No data are included. The surveys are public but cannot be redistributed here.

## Data

Place the files in the folder of the notebook (or set `RAW_DIR` in Cell 2).

| Source | Files expected | Where to get them |
|---|---|---|
| KNHANES 2014, 2016, 2018, 2020 | `HN14_ALL.sav`, `HN16_ALL.sav`, `HN18_ALL.sav`, `HN20_ALL.sav` (`.csv` also accepted) | Korea Disease Control and Prevention Agency, https://knhanes.kdca.go.kr (free registration) |
| Brazilian National Health Survey (optional, Cell 32) | `PNS_2019.txt` with `input_PNS_2019.sas`; `PNS_2013.txt` with `input_PNS_2013.sas` | Brazilian Institute of Geography and Statistics (IBGE), https://www.ibge.gov.br/en/statistics/social/health/16840-national-survey-of-health.html |
| Japanese online panel (optional, Cell 31) | `Japan.xlsx` (sheet `DataSet`) | Public FigShare dataset of Ito et al. (2015), https://doi.org/10.1371/journal.pone.0122969, also described in Doi et al. (2018), https://doi.org/10.1371/journal.pone.0199235 |

A cell whose external files are missing is skipped; the main analysis needs only the four KNHANES files.

## Running

```
pip install -r requirements.txt
jupyter lab phq9_ml_screening.ipynb
```

Run the cells from top to bottom. Cell 2 holds all settings and is the only cell to edit; the table at the top of the
notebook lists what each cell does and which files it saves.

- Results are written to `runs/main/` (tables as `.csv`, figures in `figures/`).
- The nested cross-validation (Cell 13) is the slow step (about 2 hours). Each fold is
  saved, so an interrupted run resumes, and later steps can be rerun without refitting.
- Cell 30 runs the three sensitivity analyses that require refitting (about 2 hours each on a first run) and saves
  them to `runs/sens_*`. Save the notebook before running it, because the cell reads the saved file.
- Set `'quick_test': True` in Cell 2 to check that the notebook runs end to end in a few minutes. Do not interpret
  the results of a quick test.
- `'figure_style'` changes only the text on the figures (`'default'` or `'ama'`).

The reported results were obtained with Python 3.12.7, scikit-learn 1.8.0, XGBoost 3.1.1, LightGBM 4.6.0,
interpret 0.7.4 and Optuna 4.5.0, with random seed 42.

## Applying the weighted score

`model/item_lr_weights.csv` gives the logistic regression learner of the final item model, fitted to the full KNHANES
sample, with standardization and recalibration already unwound to the original item scores (0-3):

```
log-odds = intercept + sum over the nine items (coefficient x item score)
probability = 1 / (1 + exp(-log-odds))
```

The file is provided so that others can validate the score in their own data. It was derived against a self-reported
physician diagnosis in Korean adults, needs recalibration in other populations, and is not intended for clinical use.
The primary models of the paper are ensembles of seven algorithms; they are reproduced by running the notebook.

## What is not in this repository

Files that contain individual-level data are excluded and listed in `.gitignore`: the raw survey files, the merged
data, saved predictions, SHAP values, fold files and fitted models.

## License

The code is released under the MIT License (see `LICENSE`). The survey data remain subject to the terms of their
providers.
