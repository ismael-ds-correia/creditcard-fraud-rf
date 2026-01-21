# creditcard-fraud-rf

## Sobre este projeto (objetivo de estudo)

Este repositório foi desenvolvido com foco **educacional**, com duas metas principais:

1. **Estudar o SMOTE/SMOTENC** (técnica de *oversampling* para dados desbalanceados) e observar, na prática, **como o rebalanceamento impacta** o comportamento do modelo — especialmente o trade-off entre **falsos positivos (FP)** e **falsos negativos (FN)**.
2. **Explorar métricas e formas de avaliação** para problemas de **classificação** em cenários desbalanceados, indo além da acurácia, incluindo:
   - **ROC-AUC** e **PR-AUC (Average Precision)**  
   - **Precision, Recall e F1-score** (com foco na classe minoritária — fraude)
   - **Matriz de confusão**
   - **Ajuste de threshold** para encontrar pontos de operação diferentes (ex.: maximizar F1 ou reduzir custo)

> Em problemas como detecção de fraude, a escolha do **threshold** costuma ser tão importante quanto o modelo em si, pois define o equilíbrio entre “capturar mais fraudes” e “evitar alarmes falsos”.

## O que você vai encontrar

- **Notebooks com análises passo a passo**, incluindo preparação dos dados, treinamento e comparação entre modelos **com e sem SMOTE**, além de gráficos e interpretação dos resultados:
  - `notebooks/01-exploration.ipynb` — exploração inicial e evidências do desbalanceamento
  - `notebooks/02-trainning.ipynb` — pipeline de pré-processamento, treino de Random Forest, comparação SMOTE vs. baseline, curvas PR e análise de threshold