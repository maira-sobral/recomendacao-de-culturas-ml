# Recomendação de culturas agrícolas com Machine Learning

> **EN:** Classification project that recommends the most suitable crop (22 classes) from soil and climate conditions. Exploratory analysis + comparison of 5 models with scikit-learn. Best model: Random Forest, 99.4% accuracy.

Projeto desenvolvido na graduação em Inteligência Artificial da **FIAP** (2026).

## O problema

A partir das condições do solo e do clima, qual cultura é mais adequada para plantar?
Trata-se de um problema de **classificação**: o modelo recebe 7 variáveis e prevê uma entre **22 culturas** (arroz, café, melancia, maçã, uva etc.).

| Variável | Significado |
|---|---|
| N, P, K | Nitrogênio, fósforo e potássio no solo |
| temperature | Temperatura média (°C) |
| humidity | Umidade do ar (%) |
| ph | pH do solo |
| rainfall | Chuva (mm) |
| label | Cultura (variável-alvo) |

A base tem 2.200 registros, 100 por cultura, sem valores nulos nem duplicados. Ela foi fornecida pela FIAP e segue o formato do dataset público *Crop Recommendation*.

## O que foi feito

1. **Análise exploratória:** distribuição das variáveis, correlação, chuva e umidade por cultura.
2. **Perfil ideal x culturas:** comparação de café, melancia e arroz com o perfil mediano da base.
3. **Modelagem:** separação treino/teste (70/30) estratificada, padronização com `StandardScaler` e comparação de 5 algoritmos.

## Resultados

| Modelo | Acurácia | F1-score |
|---|---|---|
| **Floresta Aleatória** | **0,994** | **0,994** |
| SVM | 0,989 | 0,989 |
| Árvore de Decisão | 0,979 | 0,979 |
| KNN | 0,979 | 0,979 |
| Regressão Logística | 0,973 | 0,973 |

**Principais conclusões:**
- A Floresta Aleatória foi o melhor modelo, mas todos acertaram mais de 97%.
- O erro mais comum foi confundir **arroz com juta**: as duas precisam de umidade alta, muita chuva e níveis parecidos de nitrogênio.
- Fósforo e potássio têm correlação forte (0,74), puxada principalmente pela maçã e pela uva.

**Limitações:** a base é limpa e balanceada demais para a vida real, e a escolha do que plantar também depende de custo e preço de mercado, que não estão nos dados. Os resultados vêm de uma única divisão treino/teste.

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook recomendacao_de_culturas.ipynb
```

## Tecnologias

Python · pandas · matplotlib · seaborn · scikit-learn · Jupyter
