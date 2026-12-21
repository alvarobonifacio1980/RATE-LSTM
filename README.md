# RATE-LSTM

[English](README.en.md)

Previsão de preços da PETR4 utilizando variações diárias como informação auxiliar. Redes LSTM com pesos compartilhados processam preços e primeiras diferenças assinadas, combinando representações e erros quadráticos de previsão.

## Experimento

800 fechamentos ajustados (13/07/2023–24/09/2026), 451 janelas de treino, 9 excluídas e 307 de teste. Normalização pelo máximo do treino para 0,9. Treinamento de dez horizontes, com foco em T+1. Quatro configurações finalistas e cinco sementes (42, 7, 21, 84, 123).

| RMSE normalizado T+1 | Valor |
|---|---:|
| Persistência | 0,01679008 |
| Melhor RATE-LSTM | 0,01671942 |
| Redução relativa | 0,42% |

Somente uma das 20 execuções RATE superou a persistência; as quatro médias ficaram acima dela. RATE superou o controle DIFF equivalente nas 20 comparações pareadas. A seleção consultou o teste: resultados exploratórios, sem confirmação de generalização temporal. Uma LSTM somente com preços e um novo período independente são controles futuros.

## Execução

Documentação inicial publicada. Notebook e arquivos de resultados pendentes de upload. O pacote preparado utiliza Google Colab e Google Drive; a auditoria dos resultados não exige treinamento. O treinamento histórico integral depende de checkpoints e intermediários não incluídos.

## Referências

- [Yadav e Nualart (2025)](https://arxiv.org/abs/2503.03302) — arquitetura de referência; [código original](https://github.com/akashyadav08/Diff_LSTM).
- [Hochreiter e Schmidhuber (1997)](https://doi.org/10.1162/neco.1997.9.8.1735).
- [Savitzky e Golay (1964)](https://doi.org/10.1021/ac60214a047).
- [Hewamalage et al. (2023)](https://doi.org/10.1007/s10618-022-00894-5).
- [Gul et al. (2026)](https://doi.org/10.1007/s00521-026-12369-5).
- [brapi](https://brapi.dev/docs/acoes/historico) — preços ajustados.

Artefato experimental, não recomendação financeira. Direitos de terceiros permanecem aplicáveis.
