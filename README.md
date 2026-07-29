# VITAL-ED

Early warning model for clinical deterioration in adult emergency department patients.
Built with TensorFlow as a pilot study for graduate research on clinical deterioration
prediction.

## Motivation

Rule-based early warning scores (NEWS, MEWS, qSOFA) are the clinical standard for
detecting deterioration in the emergency department, but they treat each observation
independently and discard temporal trajectory. This project asks whether sequence
models over repeated measurements improve on those scores, and whether attention
weights make the improvement interpretable.

## Data

> **This repository contains no patient data.**
> Datasets used here are distributed under licenses that prohibit redistribution.
> Obtain access independently.

Loaders are written against a common intermediate schema, so the data source can be
swapped via `configs/default.yaml` without touching model code.

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Roadmap

- [ ] Week 1 — environment, EDA, non-deep baseline (LR / XGBoost)
- [ ] Week 2 — `tf.data` pipeline, MLP on tabular features
- [ ] Week 3 — sequence construction, GRU / 1D-CNN
- [ ] Week 4 — attention layer, attention visualization, evaluation writeup

## Results

| Model | AUROC | AUPRC | Sensitivity @ Sp=0.85 |
|---|---|---|---|
| NEWS (rule-based) | | | |
| Logistic Regression | | | |
| XGBoost | | | |
| GRU | | | |
| GRU + Attention | | | |

## License

MIT (code only). No data is included or implied.
