# RATE-LSTM

[Português](README.md)

PETR4 stock price forecasting using signed first differences (Pₜ − Pₜ₋₁) as auxiliary information. Two shared-weight LSTM branches process prices and differences and produce ten-horizon forecasts. The auxiliary input is causal, with no smoothing or future information.

## Experiment and results

800 adjusted daily closes (July 13, 2023–September 24, 2026); 451 training windows, 9 excluded to avoid overlapping targets, and 307 test windows. Training maximum scaled to 0.9. Exploratory calibration: 115 distinct configurations, 508 recorded evaluations (seed 42). Final robustness: four finalist configurations, five seeds (42, 7, 21, 84, 123).

| Metric (normalized scale) | RATE-LSTM: best run | Persistence |
|---|---:|---:|
| T+1 RMSE | 0.01671942 | 0.01679008 |
| Aggregate T+1–T+10 RMSE | 0.16916369 | 0.13886528 |

The minima are from different runs. The best T+1 run reduced RMSE by 0.42%. Only one of 20 runs beat persistence at T+1; none of the four configuration means did. Test results informed selection; the findings are exploratory and do not establish robust improvement or temporal generalization.

## Notebooks

| Notebook | GitHub | Colab |
|---|---|---|
| Complete RATE-LSTM experiment (code and outputs) | [View](rate_lstm.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/rate_lstm.ipynb) |
| Results audit without training | [View](analise_resultados.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/analise_resultados.ipynb) |

The main notebook is a publication edition of the executed experiment, preserving the training implementation, four initial experiments, calibration, initial seed robustness, auxiliary scaling, extended calibration, and final robustness. Original RATE-only training logs and plots are retained. Mixed tables were filtered and mixed plots were recomputed from the archived predictions; initial recorded times are shown to their published precision (one decimal place). No new training was conducted for this edition.

The notebook can be viewed without execution. The audit notebook verifies metrics for 508 calibration evaluations and 20 finalist runs without training or TensorFlow. Running the main notebook from start to finish starts the potentially lengthy training process and writes new checkpoints under `execucoes_rate`, separately from historical ones. The calibration logic was checked by replaying archived predictions; full retraining and Colab execution were not repeated for this edition.

In Colab, the setup mounts Google Drive under `MyDrive/RATE-LSTM` and downloads missing inputs from GitHub. Locally, run in the repository root. `requirements.txt` records the original environment versions.

- `data/petr4.txt`: 800 adjusted closing prices, chronological order.
- `results/resultados_rate_final.zip`: metrics and predictions for 508 calibration evaluations and 20 finalist runs, rankings, configurations, normalized observations and persistence. Model weights and intermediate checkpoints are not included; initial robustness logs are available in the notebook.

See the [Portuguese README](README.md) for references and use [CITATION.cff](CITATION.cff) to cite this artifact. Experimental artifact, not financial advice. Third-party rights remain applicable.
