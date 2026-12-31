# Detecção de Fraudes em Transações

Projeto de machine learning que identifica transações fraudulentas de cartão de crédito, desenvolvido durante o **Santander Bootcamp - Dados com IA e Python**.

## O problema

Menos de 0,2% das transações do dataset são fraudes. Um modelo que nunca aponta fraude teria mais de 99% de acurácia e não serviria para nada. Por isso, a avaliação usa precision, recall e F1-Score.

## Resultados

Avaliação em 85.118 transações de teste, das quais 142 são fraudes:

| Modelo | Precision | Recall | F1 | Fraudes detectadas | Alarmes falsos |
|---|---|---|---|---|---|
| Regressão Logística | 0,840 | 0,556 | 0,669 | 79 | 15 |
| Random Forest (limiar 0,5) | 0,791 | 0,775 | 0,783 | 110 | 29 |
| Random Forest (limiar 0,619) | 0,863 | 0,754 | 0,805 | 107 | 17 |
| **XGBoost (limiar 0,5)** | **0,917** | **0,775** | **0,840** | **110** | **10** |

- O **XGBoost** teve o melhor F1: detectou 77% das fraudes com apenas 10 alarmes falsos.
- O **ajuste de limiar** reduziu os alarmes falsos do Random Forest de 29 para 17, mas deixou passar 3 fraudes a mais.

![Precision e Recall por limiar](images/limiar.png)

## O que foi feito

1. Remoção de 1.081 linhas duplicadas
2. Divisão em treino e teste, mantendo a proporção de fraudes
3. Regressão Logística como modelo base
4. Random Forest em um Pipeline, com o limiar escolhido por validação cruzada no treino
5. Comparação com XGBoost

## Dados

O dataset tem 284.807 transações. As colunas `V1` a `V28` são anonimizadas, e o notebook baixa o arquivo automaticamente [deste link](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv).

## Tecnologias

Python, pandas, NumPy, scikit-learn, XGBoost, Matplotlib e Jupyter

## Como executar

Na pasta do projeto:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/analise.ipynb
```

## Próximos passos

- Ajustar também o limiar do XGBoost
- Escolher o limiar pelo custo de cada fraude perdida e de cada alarme falso

## Autor

**João Pedro Pizarro Buldrini**