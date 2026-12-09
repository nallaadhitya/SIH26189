# ML Project Report: Synthetic Transaction Anomaly Evaluation

## Problem and objective

THE THIRD EYE is a FastAPI and React criminal-network investigation prototype.
Its live system already uses Isolation Forest to flag potentially unusual
transactions as investigative leads. This project adds a separate, offline
comparison of Isolation Forest, Local Outlier Factor (LOF), and One-Class SVM.
It does not identify people as criminals or prove criminal activity.

## Architecture and data

The live FastAPI application loads thirteen operational CSV files, builds a
NetworkX graph, and uses `backend/anomaly_detector.py`. The experiment in
`backend/ml_experiment.py` is independent: it reads only
`evaluation_data/transaction_anomaly_evaluation.csv`.

The data is fixed-seed synthetic data (`2026`). It contains 300 normal-only
training rows, 160 validation rows (120 normal, 40 synthetic anomalous), and
220 held-out test rows (160 normal, 60 synthetic anomalous). Labels are based
on explicit generation scenarios, not on model output. High-value normal
daytime, moderate normal nighttime, suspicious daytime, and suspicious
nighttime patterns deliberately overlap.

## Features and method

All models receive the same four features: log transaction amount, nocturnal
indicator, sine hour, and cosine hour. The latter three partially overlap in
what they represent; this is retained as a small, transparent baseline rather
than adding complex feature engineering. IDs, labels, split, scenario, and
metadata are excluded from input features.

`StandardScaler` is fit only on normal training data. Each one-class model is
fit only on that transformed training data. Scores negate sklearn's decision
function so a higher score consistently means more unusual. For each model,
the alert threshold is selected by maximum validation F1; F1 ties select fewer
alerts. Test labels are not used for fitting, threshold selection, or model
selection.

## Models and metrics

- Isolation Forest: isolates unusual points through random tree partitions.
- LOF (`novelty=True`): compares a new point's local density with neighbours.
- One-Class SVM: learns a boundary around normal observations.

The report includes precision, recall, F1, balanced accuracy, ROC-AUC, and
Average Precision. `average_precision` is sklearn's `average_precision_score`,
not trapezoidal precision-recall AUC. It also reports TN, FP, FN, TP and a
fit-and-score elapsed time measured with `time.perf_counter`; timing is
environment-dependent and should not be compared as a benchmark.

## Measured results

The following were measured on the fixed held-out test split after validation
threshold selection:

| Model | Precision | Recall | F1 | Balanced accuracy | ROC-AUC | Average precision | TN / FP / FN / TP |
|---|---:|---:|---:|---:|---:|---:|---|
| Isolation Forest | 0.6604 | 0.5833 | 0.6195 | 0.7354 | 0.7823 | 0.6759 | 142 / 18 / 25 / 35 |
| LOF | 0.5312 | 0.5667 | 0.5484 | 0.6896 | 0.7693 | 0.6534 | 130 / 30 / 26 / 34 |
| One-Class SVM | 0.6154 | 0.5333 | 0.5714 | 0.7042 | 0.7235 | 0.6297 | 140 / 20 / 28 / 32 |

These are synthetic benchmark measurements, not claims about law enforcement
accuracy. Overlap and contextual scenarios intentionally make the task less
trivial; many contextual patterns cannot be detected from amount and hour
alone.

## Application display and operation

Authorized investigators and administrators can read cached results at
`GET /api/ml/evaluation`. It does not retrain models per dashboard request.
The existing dashboard displays metrics, confusion-matrix counts, threshold
method, split context, and the synthetic-data warning. The live anomaly score
and offline benchmark remain separate.

Run the experiment and tests from the repository root:

```bash
python -m backend.ml_experiment --create-dataset
python -u -m backend.test_ml_experiment
python -u -m backend.test_pipeline
python -u -m backend.test_api_security
node frontend/test_api_contract.mjs
```

Then run `npm run build` inside `frontend`.

## Limitations and future work

This synthetic benchmark is small and uses only amount/time features. It has
no real authorised transaction data, temporal sequences, beneficiary context,
or independently verified outcomes. A future study would require appropriately
authorised, de-identified data, an immutable evaluation protocol, fairness and
privacy review, and human investigative verification of every model lead.

## Final implementation audit

The verified evaluation path is:

```mermaid
flowchart LR
  D[Synthetic evaluation CSV] --> S[Fixed train, validation, test splits]
  S --> P[Train-only StandardScaler]
  P --> M[IF / LOF novelty / One-Class SVM]
  M --> V[Validation-only F1 threshold]
  V --> T[Held-out test metrics]
  T --> A[Cached FastAPI endpoint]
  A --> U[React ML Evaluation panel]
```

This is independent from the live operational path: the thirteen application
CSVs feed `DataLoader`, NetworkX graph analytics, and the existing live
Isolation Forest detector. LOF and One-Class SVM are not used for live police
leads.

The repository includes separately tested, leakage-safe extractors for
transaction history (count, total/average amount, counterparties, frequency),
call history (count, duration, contacts, frequency, night activity), and
time-bounded NetworkX snapshots (degree, betweenness, neighbor and
relationship count). They discard duplicates/invalid values and exclude future
events. They are intentionally not benchmark inputs: the evaluation CSV has no
prior event stream or point-in-time graph per scored record, and whole-split
aggregates would leak future information.

## Reproducibility and timing

All model-quality outputs and thresholds were identical across two final runs.
Fit-and-score time was measured with `time.perf_counter`, so it varies with
machine load: Isolation Forest was 524.987/441.537 ms, LOF 379.753/215.341 ms,
and One-Class SVM 290.612/220.849 ms across the two runs. These are not
hardware-independent performance claims. `average_precision` is sklearn's
step-wise `average_precision_score`, not trapezoidal PR-AUC; no separate
trapezoidal PR-AUC is reported.

The frontend reads the real cached API response and renders all three model
cards, split sizes, precision/recall/F1/balanced accuracy/ROC-AUC/Average
Precision, TN/FP/FN/TP counts, plus loading/error/empty and synthetic-warning
states. Automated tests verify split isolation, train-only scaling, invalid
values, duplicate handling, score direction, thresholds, confusion metrics,
reproducibility, historical graph time boundaries, RBAC, cached API access, and
the frontend API contract.
