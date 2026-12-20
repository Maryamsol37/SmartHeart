# Phase 3 discussion

## The weak point in the baseline

272 of the 1,190 rows are exact copies, leaving 918 distinct records. A random split puts copies on both sides: 84 of the 238 Phase 2 test rows are also training rows. The Phase 2 Random Forest scored 100% on those 84 and 89.0% on the other 154.

The paper uses the same 1,190-row dataset. We only had its abstract, so we cannot say whether its authors handled the copies.

## What we changed

1. **Evaluation.** Identical rows always stay on the same side of a split, including the inner folds that train the stack.
2. **Data.** 172 cholesterol values and 1 blood pressure value of zero are treated as missing. They are imputed by regression on the other numeric features, fitted on training data only. A flag records that cholesterol was missing. Chest pain type, resting ECG and ST slope are one-hot encoded.
3. **Model.** Logistic regression combines Random Forest, Extra Trees, CatBoost and SVC. Their settings are the ones Phase 2 selected; nothing was re-tuned.

## Results

![Leakage](plots/leakage.png)

**Copies inflate the score.** Random Forest falls from 92.6% to 86.6% in cross-validation. SVC loses only 2 points and AdaBoost none, so the tree models that can memorise single rows are hit hardest. On the same 238 test rows, removing the copies from training takes Random Forest from 92.2% to 84.7%.

**The improved model is slightly ahead.** Paired over the same 50 duplicate-safe folds:

| Metric | Baseline | Improved | Difference (95% interval) | p |
|---|---|---|---|---|
| Accuracy | 86.58% | 87.44% | +0.86 points (−0.59 to +2.31) | 0.24 |
| AUC | 92.59% | 93.07% | +0.48 points (−0.03 to +1.00) | 0.07 |
| Recall | 89.31% | 90.14% | +0.83 points (−1.02 to +2.68) | 0.37 |
| Specificity | 83.19% | 84.09% | +0.91 points (−1.21 to +3.03) | 0.39 |
| Brier | 0.1040 | 0.0978 | −0.0062 (−0.0121 to −0.0004) | 0.04 |
| Average precision | 92.39% | 93.37% | +0.99 points (+0.07 to +1.90) | 0.04 |

The test corrects for folds sharing training data (Nadeau and Bengio). Eight metrics were tested without a multiple-comparison correction, so the Brier and average precision results are suggestive, not proof. On the single Phase 2 split the two models tie.

## Ablation: what caused the gain

![Ablation](plots/ablation.png)

Compared with a single Random Forest on raw features (fixed settings, so 86.46% here rather than the tuned 86.58%):

| Change | Accuracy | AUC |
|---|---|---|
| Impute only | −0.62 | −0.48 |
| Impute + flag | +0.01 | −0.05 |
| One-hot only | +0.17 | +0.10 |
| All data changes | +0.44 | +0.13 |
| Stacking only | +0.56 | +0.56 |
| Data + stacking | +0.98 | +0.63 |

- **Stacking brings most of the gain.** Its AUC interval excludes zero with or without the data changes.
- **Imputing without the flag tends to hurt.** A zero is informative: 88% of those patients have heart disease, against 48% of the rest. The flag recovers that signal.
- **The imputation method hardly matters.** The full model scores 87.4% with regression, 87.3% with KNN and 87.2% with the median.
- **CatBoost does most of the work.** Alone on the raw features it reaches 87.4%, level with the full stack. Leaving it out costs the stack the most (87.0%); leaving out Random Forest costs almost nothing.

## Trade-offs

| | Baseline | Improved |
|---|---|---|
| Training time, one process | 3.0 s, including its grid search | 5.6 s, no grid search |
| Prediction per patient | 0.08 ms | 0.23 ms |
| Explaining it | One tree ensemble | Four models and a combiner |

Both models rely on the same main inputs: ST slope first, then chest pain type (`tables/importance_improved.csv`).

## Limitations

- We treat identical rows as copies of one patient. Two real patients could match on all 11 features, though that is unlikely.
- Duplicate-safe CV also scores each distinct record once, so its patient mix differs slightly from the Phase 2 style CV. The check on the same 238 test rows avoids this, but it trains on 868 rows instead of 952.
- The missing-cholesterol flag may reflect which hospital recorded the patient. The file has no hospital column, so we could not test on an unseen hospital.
- The fixed model settings came from the Phase 2 search, which saw most of this dataset. Any advantage from that should be small, but it is not zero.
- Recall is lower for women (77%) than for men (91–92%) in both models. Only 193 of the 918 distinct records are women.
- All data comes from one merged public file, so nothing here shows how the model works in a clinic.
