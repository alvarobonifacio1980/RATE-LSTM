# RATE-LSTM

[Português](README.md)

PETR4 stock price forecasting using signed first differences (Pₜ − Pₜ₋₁) as auxiliary information. Two shared-weight LSTM branches process prices and differences and produce ten-horizon forecasts. The auxiliary input is causal, with no smoothing or future information.

## Experiment and results

800 adjusted daily closes (July 13, 2023–September 24, 2026); 451 training windows, 9 excluded to avoid overlapping targets, and 307 test windows. Training maximum scaled to 0.9. Four finalist configurations, five seeds (42, 7, 21, 84, 123).

| Metric (normalized scale) | RATE-LSTM: best run | Persistence |
|---|---:|---:|
| T+1 RMSE | 0.01671942 | 0.01679008 |
| Aggregate T+1–T+10 RMSE | 0.16916369 | 0.13886528 |

The minima are from different runs. The best T+1 run reduced RMSE by 0.42%. Only one of 20 runs beat persistence at T+1; none of the four configuration means did. Test results informed selection; the findings are exploratory and do not establish robust improvement or temporal generalization.

## Notebook

[View results](rate_lstm.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/rate_lstm.ipynb)

The notebook includes saved tables and plots and recomputes metrics from archived original predictions without retraining. Optional code trains a finalist configuration from scratch; retraining was not performed for this publication.

In Colab the setup mounts Google Drive under `MyDrive/RATE-LSTM` and downloads missing inputs from GitHub. Locally, run in the repository root. NumPy, pandas and Matplotlib are required; TensorFlow is only required for training. `requirements.txt` records original environment versions. Full Colab execution has not been tested.

- `data/petr4.txt`: 800 adjusted closing prices, chronological order.
- `results/resultados_rate.zip`: metrics and predictions for the 20 finalist runs, normalized actual prices and persistence. Trained weights are not included.

See the [Portuguese README](README.md) for references and use [CITATION.cff](CITATION.cff) to cite this artifact. Experimental artifact, not financial advice. Third-party rights remain applicable.
