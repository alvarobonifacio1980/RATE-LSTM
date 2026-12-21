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

| Notebook | Abrir |
|---|---|
| Auditoria dos resultados (recomendado) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/analise_resultados.ipynb) |
| Histórico de treinamento | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/rate_lstm.ipynb) |

Abra o notebook de auditoria e execute as células em ordem. A primeira célula monta seu Google Drive, cria `MyDrive/RATE-LSTM`, baixa os insumos públicos ausentes e verifica as dependências. Arquivos existentes são preservados. Não é necessário compartilhar o Drive pessoal nem enviar arquivos manualmente. As métricas e os gráficos são recalculados sem treinamento.

O notebook histórico preserva o experimento; o treinamento integral exige checkpoints e intermediários não incluídos. `requirements.txt` registra as versões originais; a preparação verifica importações sem substituir automaticamente os pacotes do Colab. A execução integral no Colab ainda não foi validada.

## Referências e dados

- [Yadav e Nualart (2025)](https://arxiv.org/abs/2503.03302) — arquitetura de referência; [código original](https://github.com/akashyadav08/Diff_LSTM).
- [Hochreiter e Schmidhuber (1997)](https://doi.org/10.1162/neco.1997.9.8.1735).
- [Savitzky e Golay (1964)](https://doi.org/10.1021/ac60214a047).
- [Hewamalage et al. (2023)](https://doi.org/10.1007/s10618-022-00894-5).
- [Gul et al. (2026)](https://doi.org/10.1007/s00521-026-12369-5).
- [brapi](https://brapi.dev/docs/acoes/historico) — preços ajustados.

Artefato experimental, não recomendação financeira. Direitos de terceiros permanecem aplicáveis.
