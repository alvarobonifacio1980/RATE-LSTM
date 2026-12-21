# RATE-LSTM

[English](README.en.md)

Previsão de preços da PETR4 utilizando variações diárias como informação auxiliar. A abordagem utiliza LSTM com pesos compartilhados para processar preços e primeiras diferenças assinadas (P_t − P_{t−1}), combinando as representações e os erros quadráticos de previsão de preços e variações.

## Experimento

800 fechamentos ajustados (13/07/2023–24/09/2026), 451 janelas de treino, 9 excluídas e 307 de teste. Normalização pelo máximo do treino para 0,9. Treinamento multihorizonte (10 pregões), com foco analítico em T+1. Quatro configurações finalistas, cinco sementes (42, 7, 21, 84, 123).

| Métrica T+1 (RMSE normalizado) | Valor |
|---|---:|
| Persistência | 0,01679008 |
| Melhor RATE-LSTM | 0,01671942 |
| Redução relativa | 0,42% |

Somente uma das 20 execuções RATE superou a persistência; as quatro médias ficaram acima dela. RATE superou o controle DIFF equivalente nas 20 comparações pareadas. A seleção consultou o teste: resultados exploratórios, sem confirmação de generalização temporal. Uma LSTM somente com preços e um novo período independente são controles futuros.

## Execução no Colab

Copie as pastas `data` e `results` para `MyDrive/RATE-LSTM` no Google Drive. Abra `analise_resultados.ipynb` no Colab para recalcular métricas e gráficos sem treinamento. `rate_lstm.ipynb` preserva o histórico experimental com caminhos adaptados; o treinamento integral exige checkpoints e intermediários históricos não incluídos. As versões registradas no ambiente original constam em `requirements.txt` (compatibilidade com Colab não garantida).

## Referências e dados

- [Yadav e Nualart (2025)](https://arxiv.org/abs/2503.03302) — arquitetura de referência; [código original](https://github.com/akashyadav08/Diff_LSTM).
- [Hochreiter e Schmidhuber (1997)](https://doi.org/10.1162/neco.1997.9.8.1735).
- [Savitzky e Golay (1964)](https://doi.org/10.1021/ac60214a047).
- [Hewamalage et al. (2023)](https://doi.org/10.1007/s10618-022-00894-5).
- [Gul et al. (2026)](https://doi.org/10.1007/s00521-026-12369-5).
- [brapi](https://brapi.dev/docs/acoes/historico) — preços ajustados.

Artefato experimental, não recomendação financeira. Direitos de terceiros permanecem aplicáveis.
