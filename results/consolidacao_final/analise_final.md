# Consolidação RATE-LSTM — célula 40

- 115 configurações distintas, 508 avaliações; 40 execuções de robustez; 20/20 pares favoráveis à RATE nas duas métricas.
- Melhor T+1 individual: 0.016719419; melhor agregado individual: 0.169163692.
- Os melhores valores individuais podem pertencer a configurações/sementes diferentes.
- As curvas de robustez usam médias de RMSE por horizonte, não ensemble. O RMSE agregado é calculado por execução antes da média.
- A RATE não usa SG; o SG causalmente corrigido é exclusivo dos controles DIFF. Os registros de auditoria da célula 39 foram preservados; sem pesos, não se revalida a invariância da rede treinada nesta célula.
- Seleção exploratória sobre teste já consultado. Sementes comuns medem sensibilidade à inicialização, não generalização temporal. A comparação controla hiperparâmetros e RMS, mas também incorpora a diferença de disponibilidade temporal das representações.
- Não há treinamento nesta célula.
