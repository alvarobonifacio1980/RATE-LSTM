# RATE-LSTM

[English](README.en.md)

Previsão de preços da PETR4 utilizando primeiras diferenças assinadas (Pₜ − Pₜ₋₁) como informação auxiliar. Dois ramos LSTM com pesos compartilhados processam preços e diferenças e produzem previsões para dez pregões. A entrada auxiliar é causal, sem suavização nem informação futura.

## Experimento e resultados

800 fechamentos ajustados (13/07/2023–24/09/2026), 451 janelas de treinamento, 9 excluídas para evitar sobreposição de alvos e 307 de teste. Normalização pelo máximo do treino para 0,9. Calibração exploratória: 115 configurações distintas, 508 avaliações registradas (semente 42). Robustez final: quatro configurações finalistas, cinco sementes (42, 7, 21, 84, 123).

| Métrica (escala normalizada) | RATE-LSTM: melhor execução | Persistência |
|---|---:|---:|
| RMSE T+1 | 0,01671942 | 0,01679008 |
| RMSE agregado T+1–T+10 | 0,16916369 | 0,13886528 |

Os mínimos correspondem a execuções distintas. A redução do RMSE T+1 na melhor execução foi de 0,42%. Apenas uma das 20 execuções superou a persistência em T+1; nenhuma média por configuração a superou. A seleção consultou o teste: resultados exploratórios, sem evidência de melhoria robusta ou confirmação de generalização temporal.

## Notebooks

| Notebook | GitHub | Colab |
|---|---|---|
| Experimento RATE-LSTM completo (código e saídas) | [Visualizar](rate_lstm.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/rate_lstm.ipynb) |
| Auditoria sem treinamento | [Visualizar](analise_resultados.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alvarobonifacio1980/RATE-LSTM/blob/main/analise_resultados.ipynb) |

O notebook principal constitui a edição de publicação do código experimental executado: preserva a implementação de treinamento, os quatro testes iniciais, a calibração, a robustez inicial, os testes de amplificação da série auxiliar, a calibração ampliada e a robustez final. São mantidos os registros de treinamento e os gráficos originais exclusivos do RATE. Tabelas que misturavam controles foram filtradas e os gráficos mistos foram recalculados com as previsões registradas; os tempos dos gráficos iniciais foram preservados com a precisão publicada (uma casa decimal). Não houve novo treinamento nesta edição.

Para consultar os resultados, **não é necessário executar o notebook**. O notebook de auditoria verifica as métricas das 508 avaliações de calibração e das 20 execuções finalistas, sem precisar dos pesos ou do TensorFlow. A execução integral do notebook principal inicia o treinamento completo, potencialmente longo, e grava novos checkpoints em `execucoes_rate`, sem sobrescrever checkpoints anteriores. A lógica da calibração foi verificada por replay das previsões históricas; o treinamento integral e a execução no Colab não foram repetidos nesta edição.

No Colab, a primeira célula monta o Google Drive em `MyDrive/RATE-LSTM` e baixa os insumos ausentes do repositório. Localmente, execute na raiz do projeto. O arquivo `requirements.txt` registra as versões do ambiente original.

- `data/petr4.txt`: 800 fechamentos ajustados em ordem cronológica.
- `results/resultados_rate_final.zip`: métricas e previsões das 508 avaliações de calibração e 20 execuções finalistas, rankings, configurações, preços reais normalizados e persistência. Não contém pesos treinados nem os checkpoints intermediários. Registros das robustezes iniciais disponíveis no notebook.

## Referências e dados

- [Yadav e Nualart (2025)](https://arxiv.org/abs/2503.03302) — inspiração arquitetural; [código de referência](https://github.com/akashyadav08/Diff_LSTM).
- [Hochreiter e Schmidhuber (1997)](https://doi.org/10.1162/neco.1997.9.8.1735).
- [Hewamalage et al. (2023)](https://doi.org/10.1007/s10618-022-00894-5).
- [brapi](https://brapi.dev/docs/acoes/historico) — preços ajustados.

Utilize o arquivo [CITATION.cff](CITATION.cff) para citar o artefato. Artefato experimental, não recomendação financeira. Direitos de terceiros permanecem aplicáveis.
