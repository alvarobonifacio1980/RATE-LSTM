# RATE-LSTM

[Português](README.md)

PETR4 stock price forecasting using daily price changes as auxiliary information. Shared-weight LSTM branches process prices and signed first differences.

800 adjusted daily closes (July 13, 2023–September 24, 2026); 451 training windows, 9 excluded windows and 307 test windows. Ten-horizon training with analysis focused on T+1.

Best normalized T+1 RMSE: 0.01671942 versus 0.01679008 for persistence (0.42% reduction). Only one of 20 RATE runs beat persistence; all four configuration means were worse. RATE beat the matched DIFF control in all 20 paired comparisons. Test results informed configuration selection; findings are exploratory.

Initial documentation published; notebook and result files pending upload. The prepared package uses Google Colab and Google Drive. Full historical training requires intermediate files and checkpoints not included.

See the Portuguese README for references. Experimental artifact, not financial advice.
