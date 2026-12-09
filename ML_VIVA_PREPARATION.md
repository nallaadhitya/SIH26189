# ML Viva Preparation — THE THIRD EYE (SIH 189)

## One-minute introduction

THE THIRD EYE is a criminal-network investigation prototype built with FastAPI,
React, NetworkX, and synthetic CSV data. Its live workflow uses Isolation
Forest and transparent rules to flag unusual transactions as leads. Separately,
our ML semester experiment compares Isolation Forest, Local Outlier Factor, and
One-Class SVM on a fixed synthetic transaction dataset. The experiment is
offline, reproducible, role-protected in the API, and does not claim that a
person is criminal or that a lead is evidence.

## Three-minute explanation

The system joins people, calls, transactions, vehicles, CCTV, FIR, and other
records into a NetworkX graph. The graph supports relationship exploration and
centrality-based investigation priorities. The live detector in
`anomaly_detector.py` is unchanged: it uses Isolation Forest with transaction
amount and time features plus operational rule explanations.

For the ML comparison, `ml_experiment.py` uses a separate deterministic CSV.
There are 300 normal training records, 160 validation records, and 220 held-out
test records. We fit `StandardScaler` and each one-class model on normal training
data only. We choose each alert threshold on validation F1 only, then evaluate
once on the test set. Score direction is standardized so a larger score always
means more unusual.

The benchmark uses log amount, a nocturnal flag, and cyclic sine/cosine hour
features. We also implemented transaction-history, call-history, and
time-bounded graph feature extractors, but do not use them in this benchmark:
the evaluation data does not supply a safe historical context per row. This
avoids future-data leakage. FastAPI serves a cached result at
`GET /api/ml/evaluation` only to investigators and administrators; the React
panel shows the real response, split sizes, metrics, and warning.

## Key concepts

- **Why ML?** It prioritizes unusual patterns for human review; it does not make
  legal conclusions.
- **Isolation Forest:** randomly splits feature space; unusual points become
  isolated in fewer splits.
- **LOF:** compares a point's local density with nearby normal points. Here it
  uses `novelty=True` so it can score unseen validation/test data.
- **One-Class SVM:** learns a boundary around normal observations; points
  outside it are potential anomalies.
- **Unsupervised vs supervised:** model fitting is one-class/unsupervised on
  normal data. Synthetic labels are used only to calibrate validation thresholds
  and report held-out evaluation metrics.
- **Centrality:** degree measures direct connections; betweenness measures how
  often a node bridges shortest paths. Both are graph-analysis signals, not
  proof of wrongdoing.
- **Leakage prevention:** no labels, IDs, split names, or scenarios are model
  inputs; scaling/model fitting use train only; validation selects thresholds;
  test labels are untouched until final scoring.
- **Metrics:** precision is the share of alerts that are synthetic anomalies;
  recall is the share found; F1 balances them; ROC-AUC assesses score ranking;
  Average Precision summarizes the precision-recall curve; the confusion matrix
  lists TN, FP, FN, TP.

## Current held-out results

| Model | Precision | Recall | F1 | ROC-AUC | Average Precision | TN / FP / FN / TP |
|---|---:|---:|---:|---:|---:|---|
| Isolation Forest | 0.6604 | 0.5833 | 0.6195 | 0.7823 | 0.6759 | 142 / 18 / 25 / 35 |
| LOF | 0.5312 | 0.5667 | 0.5484 | 0.7693 | 0.6534 | 130 / 30 / 26 / 34 |
| One-Class SVM | 0.6154 | 0.5333 | 0.5714 | 0.7235 | 0.6297 | 140 / 20 / 28 / 32 |

## Likely viva questions

1. **Why use synthetic data?** Authorised labelled policing data was not
   available; synthetic data makes the demonstration reproducible, not real-world validated.
2. **Why normal-only training?** These are one-class anomaly models designed to
   learn expected activity when confirmed anomaly labels are scarce.
3. **Why use validation labels?** Only to choose an operating threshold; they
   are not used to train the one-class models.
4. **Why not use test labels for threshold tuning?** That would overfit the test
   set and invalidate final metrics.
5. **Why log-transform amount?** Amounts are skewed; `log1p` reduces extreme
   magnitude differences while accepting zero.
6. **Why sine and cosine of hour?** Midnight and 23:00 are close in time, which
   ordinary numeric hours cannot represent well.
7. **Why also use nocturnal?** It gives an interpretable indicator for a
   domain-relevant time band.
8. **Why do model results differ?** Their definitions of unusualness differ:
   isolation, local density, and a learned boundary.
9. **What is a false positive?** A normal synthetic record incorrectly alerted.
10. **What is a false negative?** A synthetic anomaly the model missed.
11. **Why is Average Precision useful?** It focuses on precision/recall across
   score thresholds, useful when anomalies are less common.
12. **Why distinguish Average Precision from PR-AUC?** sklearn's AP is a
   step-wise summary and is not the same as trapezoidal PR-curve area.
13. **How are graph features safe?** The extractor accepts only relationships
   inside a historical window; future interactions are excluded.
14. **Why exclude graph/history features from the benchmark?** The CSV lacks
   time-safe per-row history; adding whole-dataset aggregates would leak data.
15. **Why use FastAPI?** It provides typed, role-protected Python endpoints
   close to graph and ML code.
16. **Why NetworkX?** It represents entities and their relationships and
   provides graph measures such as centrality and paths.
17. **How does React receive results?** It fetches the protected cached API with
   the signed session token and renders the returned values.
18. **Does a high score prove crime?** No. It is an investigative lead requiring
   independent police verification.

## Suggested demonstration sequence

1. Start both servers and show `/api/health`.
2. Login as investigator and select a case.
3. Show graph/risk summary, then the three ML cards and synthetic disclaimer.
4. Explain splits, train-only preprocessing, validation thresholding, and test
   results.
5. Login as constable to show the ML evaluation restriction.
6. Optionally show a public report progressing to verified FIR conversion.
