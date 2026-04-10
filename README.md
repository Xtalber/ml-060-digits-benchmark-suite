# Handwritten Digits — Multi-Model Benchmark Suite

Optical Character Recognition: Side-by-side benchmark across linear, bagging, and boosting families on the Handwritten Digits dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`LogisticRegression`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.9722, f1=0.9722 |
| RandomForest | accuracy=0.9611, f1=0.9608 |
| ExtraTrees | accuracy=0.9694, f1=0.9694 |
| HistGradientBoosting | accuracy=0.9583, f1=0.9579 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-04-29`) represent a synthetic retrospective demonstration timeline.
