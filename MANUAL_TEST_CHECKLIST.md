# Manual Demonstration Checklist

Browser automation was not used for this verification. Complete these checks
with the backend and frontend running locally.

## Start

- [ ] Run `python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000`.
- [ ] Open `http://127.0.0.1:8000/api/health`; expect `status: active` and
  non-zero node, edge, and case counts.
- [ ] In `frontend`, run `npm run dev -- --host 127.0.0.1 --port 5173` and open
  `http://127.0.0.1:5173`.

## Role and ML evaluation checks

- [ ] Sign in as `investigator_demo`; the case directory loads and opening a
  case shows its risk, graph counts, XAI items, and ML Evaluation panel.
- [ ] Confirm all three cards show precision, recall, F1, balanced accuracy,
  ROC-AUC, Average Precision, and TN/FP/FN/TP counts.
- [ ] Confirm the panel labels the result as a synthetic benchmark and shows
  train/validation/test split context and the disclaimer.
- [ ] Sign out and sign in as `constable_demo`; confirm the ML panel is absent.
- [ ] Sign in as `admin_demo`; confirm the ML panel is visible.
- [ ] With DevTools Network open, reload the investigator dashboard; confirm
  `GET /api/ml/evaluation` returns HTTP 200 and its displayed values match the
  response. Confirm there are no failed API requests or console errors.

## Existing workflow regression checks

- [ ] Open `/report-crime`, send an OTP, verify it, and submit a report; expect
  a `TRD-2026-...` reference and no immediate case-graph change.
- [ ] As a constable, verify then convert that report; expect a new case ID and
  a successful graph rebuild.
- [ ] Re-open the investigator dashboard and confirm the existing case
  selection flow still succeeds.

Record the browser, operating system, date, pass/fail result, and any network
or console error beside each item before the final demonstration.
