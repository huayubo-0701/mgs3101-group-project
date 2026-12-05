# MGS 3101 — Nonprofit Lead Conversion Analysis

Analyze first-time gifts among contacted prospective donors using synthetic
2025 classroom data. Yubo's initial project draft is retained; Quanyin's Part 4
update improves validation, interpretation and presentation.

## Responsibilities

| Member | Scope |
|---|---|
| Yubo Hua | Parts 1–3; initial draft |
| Quanyin Li | Part 4; GitHub coordination |
| Boyuan Ning | Parts 5–6 |

## Run the analysis

1. Install Python 3.11 or later and the packages in requirements.txt.
2. Keep Nonprofit_Lead_Conversion_2025.csv beside the notebook.
3. Open Nonprofit_Lead_Conversion_Analysis.ipynb in VS Code or Jupyter.
4. Use TEST_SIZE = 0.25, SEED = 17 and CONTACT_SHARE = 0.20 for the main results.
5. Restart and run all cells after final integration to refresh every output.

Installation command: python -m pip install -r requirements.txt

## Part 4

- Outreach-time predictors only; training-only categorical preprocessing.
- Majority baseline, 0.5 cutoff, fixed top-20% contact rule.
- Precision, recall, F1, ROC AUC, average precision and odds ratios.
- Green confusion matrices, contact-budget/lift curves, ROC and precision–recall.
- Supplementary temporal validation on the final three campaigns; training
  campaigns must finish before the earliest held-out outreach.

The main random split has ROC AUC 0.567, 6.06% precision and 30.30% recall at
20% capacity. The temporal split has ROC AUC 0.559, 5.49% precision and 20.83%
recall, showing that the ranking is weak. No real-world or causal claim is made.

See PART4_GUIDE.md for Quanyin's Chinese study notes; COLLABORATION.md for
integration tasks; CONTRIBUTIONS.md for actual attribution and pending evidence.

## Method references

- https://scikit-learn.org/stable/auto_examples/compose/plot_column_transformer_mixed_types.html
- https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html
