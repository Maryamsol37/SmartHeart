# Phase 3 requirements and where each one is met

Status: **Done** = finished and checked. **You** = only the team can do it.

## What to submit

| Requirement | Result | Where | Status |
|---|---|---|---|
| Working code for baseline and improved, each running end to end | Notebooks 06 to 09 and the five Phase 2 notebooks all ran from top to bottom | `notebooks/phase3/`, `notebooks/` | Done |
| README | Setup, commands, results, file list | `README.md` | Done |
| Fixed seeds | 42 for the Phase 2 split, 0 to 9 for repeated runs. Repeated full runs on the same computer gave the same numbers | Notebooks 06, 07 and 08 | Done |
| Results: improved vs Phase 2 baseline vs paper | Original split accuracy: paper 92.86%, baseline 92.86%, improved 92.02%. Duplicate-safe CV: baseline 86.6%, improved 87.4% (the paper has no such number) | `README.md`, slide 5, notebook 09 | Done |
| Ablation: which change caused the gain | Accuracy points: data changes +0.44, stacking +0.56, both +0.98 | Notebook 09, slide 6 | Done |
| Discussion: why, trade-offs, limitations | Training 5.6 s vs 3.0 s, harder to explain, six limitations listed | Notebook 09, `DISCUSSION.md`, slide 8 | Done |
| Presentation slides | 8 slides with speaker notes | Slides link | Done |

## Important rules

| Rule | Result | Status |
|---|---|---|
| Tuning alone does not count; it must be your own change to the method | Three method changes: duplicate-safe evaluation, data cleaning (missing values, flag, one-hot), and a stacked model. Nothing was re-tuned | Done |
| Same dataset | The same 1,190-row file | Done |
| Same splits | Both models ran on the original Phase 2 split. Both also ran on identical duplicate-safe folds, which are new in Phase 3 | Done, be ready to explain |
| Same metrics | All eight Phase 2 test metrics: accuracy, recall, specificity, precision, F1, AUC, average precision, Brier | Done |
| Several seeds or CV folds | 10 seeds × 5 folds = 50 paired results | Done |
| No gain is acceptable if the analysis is honest | Accuracy +0.86 points, p = 0.24, reported as not significant. On the original split the improved model is slightly lower (92.02% vs 92.86%) | Done |

## Marking sheet

| Item | Marks | Covered by | Status |
|---|---|---|---|
| A1 Baseline and motivation | 2 | Slide 2 | Done |
| A2 Proposed improvement | 3 | Slide 3 | Done |
| A3 Results vs baseline | 3 | Slides 4, 5 and 7 | Done |
| A4 Clarity and time, all members involved, 5 minutes | 2 | Slides and notes are ready | **You:** split the slides and rehearse with a timer |
| B1 Working code | 3 | README, seeds, identical rerun | Done |
| B2 Fair comparison | 3 | Same folds for both models, 50 paired results | Done |
| B3 Ablation | 2 | Slide 6 | Done |
| B4 Discussion and limits | 2 | Slide 8, `DISCUSSION.md` | Done |
| C Individual question | 5 | | **You:** each member prepares their own part |
