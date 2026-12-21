# RATE-LSTM

[English](README.en.md)

Previsão de preços da PETR4 utilizando primeiras diferenças assinadas (Pₜ − Pₜ₋₁) como informação auxiliar. Dois ramos LSTM com pesos compartilhados processam preços e diferenças e produzem previsões para dez pregões. A entrada auxiliar é causal, sem suavização nem informação futura.

## Experimento e resultados

800 fechamentos ajustados (13/07/2023–24/09/2026), 451 janelas de treinamento, 9 excluídas para evitar sobreposição de alvos e 307 de teste. Normalização pelo máximo do treino para 0,9. Quatro configurações finalistas, cinco sementes (42, 7, 21, 84, 123).

| Métrica (escala normalizada) | RATE-LSTM: melhor execução | Persistência |
|---|---:|---:|
| RMSE T+1 | 0,01671942 | 0,01679008 |
| RMSE agregado T+1–T+10 | 0,16916369 | 0,13886528 |

Os mínimos correspondem a execuções distintas. A redução do RMSE T+1 na melhor execução foi de 0,42%. Apenas uma das 20 execuções superou a persistência em T+1; nenhuma média por configuração a superou. A seleção consultou o teste: resultados exploratórios, sem evidência de melhoria robusta ou confirmação de generalização temporal.

## Notebook

[Visualizar resultados](rate_lstm.ipynb) · [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/rate_lstm.ipynb)

O notebook apresenta as tabelas e os gráficos com saídas já registradas. A execução recalcula as métricas das previsões originais, sem treinar novamente. Inclui a implementação do treinamento opcional de uma configuração finalista do zero; o treinamento não foi repetido nesta publicação.

No Colab, a primeira célula monta o Google Drive em `MyDrive/RATE-LSTM` e baixa os insumos ausentes do repositório. Localmente, execute na raiz do projeto. São necessários NumPy, pandas e Matplotlib; TensorFlow é necessário apenas para treinar. `requirements.txt` registra as versões originais. A execução no Colab não foi testada integralmente.

- `data/petr4.txt`: 800 fechamentos ajustados em ordem cronológica.
- `results/resultados_rate.zip`: métricas e previsões das 20 execuções finalistas, preços reais normalizados e persistência. Não contém pesos treinados.

## Referências e dados

- [Yadav e Nualart (2025)](https://arxiv.org/abs/2503.03302) — inspiração arquitetural; [código de referência](https://github.com/akashyadav08/Diff_LSTM).
- [Hochreiter e Schmidhuber (1997)](https://doi.org/10.1162/neco.1997.9.8.1735).
- [Hewamalage et al. (2023)](https://doi.org/10.1007/s10618-022-00894-5).
- [brapi](https://brapi.dev/docs/acoes/historico) — preços ajustados.

Utilize o arquivo [CITATION.cff](CITATION.cff) para citar o artefato. Artefato experimental, não recomendação financeira. Direitos de terceiros permanecem aplicáveis.
