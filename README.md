# SmartHeart

Reproduction (Phase 2) and improvement (Phase 3) of *SmartHeart: A conceptual framework for explainable machine learning in cardiovascular risk prediction*, Mridha et al., Computers in Biology and Medicine, 2025, [doi:10.1016/j.compbiomed.2025.111221](https://doi.org/10.1016/j.compbiomed.2025.111221).

Dataset: `data/raw/heart_statlog_cleveland_hungary_final.csv` (1,190 rows, 11 clinical features, binary target).

## Setup

Python 3.13.

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Run

Open the notebooks in VS Code or Jupyter, pick the `.venv` kernel, and run them in order.

**Phase 2:** `notebooks/01` to `notebooks/05`. They overwrite `data/processed/`, `models/` and `results/model_training/`.

**Phase 3:** `notebooks/phase3/`. They need the test predictions saved by notebook 04, which are already in the repository.

| Notebook | What it does | Time |
|---|---|---|
| `06_duplicates_and_splits` | Finds the duplicate rows and saves the splits every model uses | seconds |
| `07_baseline_experiments` | Runs the six Phase 2 models on every split | about 6 min |
| `08_improved_model` | Builds the improved model, then runs it and its ablation variants | about 9 min |
| `09_comparison_and_ablation` | Tables, tests, plots, discussion | about 1 min |

Times are from a 12-thread laptop. Phase 3 tables, plots and predictions go to `results/phase3/`.

## Phase 3 in short

272 of the 1,190 rows are exact copies of other rows. In the Phase 2 split, 84 of the 238 test rows also sit in the training set. We keep copies on one side of every split, clean the impossible zeros, and stack four models.

| Random Forest vs improved | Paper (abstract) | Phase 2 baseline | Improved |
|---|---|---|---|
| Original split, accuracy (seed 42) | 92.86% | 92.86% | 92.02% |
| Original split, AUC (seed 42) | 97.14% | 97.07% | 97.22% |
| Original split, accuracy (mean of 11 seeds) | not reported | 92.2% | 92.1% |
| Same 238 test rows, copies removed from training (mean of 11 seeds) | not reported | 84.7% | 84.8% |
| **Duplicate-safe CV, accuracy** (10 seeds × 5 folds) | not reported | 86.6% ± 2.7 | 87.4% ± 2.4 |
| **Duplicate-safe CV, AUC** | not reported | 92.6% ± 1.7 | 93.1% ± 1.8 |
| **Duplicate-safe CV, Brier** (lower is better) | not reported | 0.104 | 0.098 |

The accuracy gain is not statistically significant. Read [results/phase3/DISCUSSION.md](results/phase3/DISCUSSION.md) for the ablation, the tests and the limitations.

## Files

| Path | What it is |
|---|---|
| `notebooks/` | Phase 2 notebooks, 01 to 05 |
| `notebooks/phase3/` | Phase 3 notebooks, 06 to 09 |
| `results/phase3/tables/`, `results/phase3/plots/` | Phase 3 results |
| `results/phase3/DISCUSSION.md` | Why it worked, trade-offs, limitations |
| `results/phase3/REQUIREMENTS.md` | Each course requirement next to its result |

Seeds: the Phase 2 split uses 42. Repeated runs use 0 to 9 for both folds and models.
