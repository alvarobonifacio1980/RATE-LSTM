# RATE-LSTM

[Português](README.md)

PETR4 stock price forecasting using daily price changes as auxiliary information. Shared-weight LSTM branches process prices and signed first differences, combining representations and squared prediction losses.

## Experiment

800 adjusted daily closes (July 13, 2023–September 24, 2026); 451 training windows, 9 excluded windows and 307 test windows. Training maximum scaled to 0.9. Ten-horizon training, with analysis focused on T+1. Four finalist configurations and five seeds (42, 7, 21, 84, 123).

Best normalized T+1 RMSE: 0.01671942 versus 0.01679008 for persistence (0.42% reduction). Only one of 20 RATE runs beat persistence; all four configuration means were worse. RATE beat the matched DIFF control in all 20 paired comparisons. Test results informed configuration selection; findings are exploratory and do not establish temporal generalization. A price-only LSTM and a new independent period are future controls.

## Colab

| Notebook | Open |
|---|---|
| Results audit (recommended) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/analise_resultados.ipynb) |
| Historical training notebook | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/rate_lstm.ipynb) |

Open the results audit notebook and run its cells in order. The first code cell mounts your Google Drive, creates `MyDrive/RATE-LSTM`, downloads missing public inputs and checks required imports. Existing files are preserved. No personal Drive sharing or manual upload is needed. Metrics and plots are recomputed without training.

The historical notebook preserves the experimental history; full training requires historical checkpoints and intermediate files not included. `requirements.txt` records original environment versions; the setup checks imports rather than automatically replacing Colab packages. End-to-end execution in Colab has not yet been verified.

See the [Portuguese README](README.md) for references and data provenance. Experimental artifact, not financial advice. Third-party rights remain applicable.
