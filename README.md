<h1 align='center'>Predição de Vitórias em League of Legends (LoL)</h1>

## 📌 Sobre o Projeto

<div style="text-align: justify">

Projeto de Ciência de Dados desenvolvido com o objetivo de analisar indicadores de partidas de *League of Legends*, utilizando técnicas de <em>Machine Learning</em> para prever o resultado da equipe azul com base nas informações disponíveis nos primeiros 10 minutos de jogo.

</div>

<div style="text-align: justify">

A proposta é explorar os dados, identificar padrões associados às vitórias e derrotas e desenvolver modelos preditivos capazes de classificar o resultado das partidas. Além disso, os resultados foram apresentados por meio de visualizações interativas no <em>Power BI</em> e de uma apresentação desenvolvida no <em>PowerPoint</em>.

</div>

---

## 🛠 Tecnologias Utilizadas

<div align="center">

  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Pandas-Análise_de_Dados-150458?logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/NumPy-Computação_Científica-013243?logo=numpy&logoColor=white">
  <img src="https://img.shields.io/badge/Matplotlib-Visualização-11557C?logo=matplotlib&logoColor=white">
  <img src="https://img.shields.io/badge/Seaborn-Visualização-4C72B0?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Scikit--learn-Machine_Learning-F7931E?logo=scikitlearn&logoColor=white">
  <img src="https://img.shields.io/badge/XGBoost-Gradient_Boosting-189B5A">
  <img src="https://img.shields.io/badge/Jupyter_Notebook-Análise-F37626?logo=jupyter&logoColor=white">
  <img src="https://img.shields.io/badge/Power_BI-Dashboard-F2C811?logo=powerbi&logoColor=black">
  <img src="https://img.shields.io/badge/PowerPoint-Apresentação-B7472A?logo=microsoftpowerpoint&logoColor=white">
  <img src="https://img.shields.io/badge/Git-Versionamento-F05032?logo=git&logoColor=white">
  <img src="https://img.shields.io/badge/GitHub-Repositório-181717?logo=github&logoColor=white">

</div>

---

## 🎯 Objetivos do projeto

Em partidas competitivas de *League of Legends*, diversos indicadores podem demonstrar como uma equipe está se desenvolvendo durante o jogo. Entretanto, uma vantagem inicial não representa necessariamente uma vitória, pois acontecimentos posteriores podem modificar o resultado.

Diante desse cenário, o projeto busca:

- Analisar os indicadores das equipes azul e vermelha durante os primeiros 10 minutos de partida.
- Identificar padrões e relações entre os indicadores e o resultado final.
- Investigar quais características apresentam maior associação com as vitórias e derrotas.
- Desenvolver e comparar diferentes modelos de *Machine Learning* para classificação do resultado.
- Identificar as variáveis mais relevantes para as previsões.
- Apresentar os resultados por meio de um *dashboard* interativo no *Power BI*.

---

## 🎲 Base de dados

O conjunto de dados utilizado foi obtido no *Kaggle*:

- **Dataset:** [League of Legends Diamond Ranked Games (10 min)](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min).

A base possui **9.879 registros e 40 colunas**, contendo informações de partidas ranqueadas de *League of Legends*, com indicadores relacionados às equipes azul e vermelha.

Entre as informações disponíveis estão indicadores de combate, economia, experiência, visão e controle de objetivos.

### Grupos de variáveis

- **Combate:** eliminações (*blueKills* e *redKills*), mortes (*blueDeaths* e *redDeaths*) e assistências (*blueAssists* e *redAssists*).

- **Economia:** ouro total acumulado (*blueTotalGold* e *redTotalGold*), ouro por minuto (*blueGoldPerMin* e *redGoldPerMin*) e diferença de ouro entre as equipes (*blueGoldDiff* e *redGoldDiff*).

- **Experiência e progressão:** experiência total (*blueTotalExperience* e *redTotalExperience*), nível médio dos campeões (*blueAvgLevel* e *redAvgLevel*) e diferença de experiência (*blueExperienceDiff* e *redExperienceDiff*).

- **Visão:** sentinelas posicionadas (*blueWardsPlaced* e *redWardsPlaced*) e sentinelas destruídas (*blueWardsDestroyed* e *redWardsDestroyed*).

- **Controle de objetivos:** dragões (*blueDragons* e *redDragons*), Arautos (*blueHeralds* e *redHeralds*), monstros épicos (*blueEliteMonsters* e *redEliteMonsters*) e torres destruídas (*blueTowersDestroyed* e *redTowersDestroyed*).

- ***Farm*:** tropas eliminadas (*blueTotalMinionsKilled* e *redTotalMinionsKilled*) e monstros da selva eliminados (*blueTotalJungleMinionsKilled* e *redTotalJungleMinionsKilled*).

- **Variável-alvo (*Target*):** resultado da equipe azul (*blueWins*), utilizado para identificar se a equipe venceu ou perdeu a partida.

### Variável-alvo

A variável *`blueWins`* representa o resultado da equipe azul:

| Valor | Significado | Registros |
|---|---|---:|
| 0 | Derrota | 4.949 (50,10%) |
| 1 | Vitória | 4.930 (49,90%) |

A distribuição da variável-alvo apresenta equilíbrio entre as duas classes, com uma diferença de apenas 19 partidas.

---

## 📘 Metodologia

O projeto foi dividido em etapas para organizar o processo de análise e desenvolvimento dos modelos.

### Análise exploratória dos dados (EDA)

Inicialmente, foi realizada uma análise exploratória para compreender a distribuição das variáveis e investigar possíveis relações com o resultado das partidas.

As análises foram organizadas em diferentes grupos:

- Distribuição da variável-alvo.
- Distribuição dos indicadores e identificação de possíveis valores extremos.
- Comparação dos indicadores entre vitórias e derrotas.
- Análise de indicadores de combate e controle de objetivos.
- Distribuição das diferenças de ouro e experiência.
- Matriz de correlação entre as variáveis.

As visualizações foram acompanhadas de *insights* para identificar padrões e características associadas às vitórias e derrotas da equipe azul.

### Pré-processamento

Para preparar os dados para os algoritmos, foram utilizadas técnicas de pré-processamento com *`Pipeline`* e *`ColumnTransformer`*.

As etapas incluíram:

- Verificação de valores ausentes e registros duplicados.
- Remoção da coluna `gameId`, por representar apenas um identificador.
- Seleção das variáveis utilizadas na modelagem.
- Remoção de variáveis redundantes ou derivadas, como `blueEliteMonsters`, `blueCSPerMin` e `blueGoldPerMin`.
- Divisão dos dados em treinamento (80%) e teste (20%).
- Imputação preventiva de valores ausentes.
- Padronização de variáveis numéricas com `StandardScaler`, quando necessário.

A padronização foi aplicada aos modelos sensíveis à escala das variáveis, enquanto os modelos baseados em árvores foram treinados sem essa transformação.

### Modelagem

Foram desenvolvidos e comparados diferentes algoritmos de classificação:

- **Logistic Regression:** modelo de classificação baseado em uma função logística.
- **Random Forest:** modelo baseado em múltiplas árvores de decisão.
- **XGBoost:** algoritmo de *boosting* que combina árvores de decisão.
- **LinearSVC:** classificador baseado em máquinas de vetores de suporte.
- **Voting Classifier:** combinação de *Logistic Regression* e *LinearSVC* calibrado, utilizando a estratégia *Soft Voting*.

A otimização dos hiperparâmetros foi realizada individualmente para os quatro modelos-base utilizando `RandomizedSearchCV`.

### Avaliação dos modelos

O desempenho dos algoritmos foi analisado por meio de diferentes métricas:

- *Accuracy*
- *Precision*
- *Recall*
- *F1-score*
- ROC-AUC
- Matriz de confusão
- Validação cruzada (*Cross-Validation*)

Também foi realizada a análise da importância das variáveis para compreender quais indicadores mais contribuíram para as previsões.

Para a validação cruzada dos modelos-base, foi utilizado `StratifiedKFold` com 5 divisões.

---

## 🧮 Resultados

Após o desenvolvimento e a comparação dos modelos, foram observadas diferenças de desempenho entre os algoritmos.

### Tabela com o desempenho geral dos modelos

| **Métrica** | `LogisticRegression` | `RandomForest` | `XGBoost` | `LinearSVC` | `VotingClassifier` |
| --- | --- | --- | --- | --- | --- |
| `Accuracy (treino)` | 0.73 | **0.81** | 0.74 | 0.73 | 0.73 |
| `Accuracy (Validação Cruzada)` | 0.73 | 0.73 | 0.73 | 0.73 | --- |
| `Desvio Padrão (Validação Cruzada)` | **0.0100** | 0.0084 | 0.0098 | 0.0119 | --- |
| `ROC-AUC` | **0.82** | 0.81 | 0.81 | **0.82** | **0.82** |

### Tabela com as métricas de avaliação no conjunto de teste

| **Métrica** | `LogisticRegression` | `RandomForest` | `XGBoost` | `LinearSVC` | `VotingClassifier` |
| --- | --- | --- | --- | --- | --- |
| `Accuracy` | **0.73** | **0.72** | **0.73** | **0.73** | **0.73** |
| `Precission (classe 0)` | 0.73 | 0.72 | 0.73 | 0.73 | **0.74** |
| `F1-score (classe 0)` | **0.73** | **0.73** | **0.73** | 0.72 | **0.73** |
| `Recall (classe 0)` | 0.72 | **0.74** | **0.74** | 0.72 | 0.72 |
| `Precission (classe 1)` | 0.73 | 0.73 | 0.73 | 0.73 | 0.73 |
| `F1-score (classe 1)` | 0.73 | 0.72 | 0.73 | 0.73 | **0.74** |
| `Recall (classe 1)` | **0.74** | 0.71 | 0.73 | 0.73 | **0.74** |

### Tabela da matriz de confusão no conjunto de teste

| **Métrica** | `LogisticRegression` | `RandomForest` | `XGBoost` | `LinearSVC` | `VotingClassifier` |
| --- | --- | --- | --- | --- | --- |
| `Verdadeiros negativos (TN)` | 709 | 725 | **727** | 710 | 708 |
| `Falsos positivos (FP)` | 274 | 258 | **256** | 273 | 275 |
| `Falsos negativos (FN)` | 259 | 287 | 273 | 267 | **255** |
| `Verdadeiros positivos (TP)` | 734 | 706 | 720 | 726 | **738** |
| `Total de acertos` | 1.443 | 1.431 | **1.447** | 1.436 | 1.446 |
| `Total de erros` | 533 | 545 | **529** | 540 | 530 |

### Modelo escolhido: *XGBoost*

O *XGBoost* apresentou o maior número de previsões corretas no conjunto de teste, alcançando:

- **Accuracy:** 0,73
- **ROC-AUC:** 0,81
- **Total de acertos:** 1.447
- **Total de erros:** 529

Embora o *Voting Classifier* tenha apresentado resultados muito próximos, com 1.446 acertos, o *XGBoost* foi escolhido por apresentar o maior número de previsões corretas no conjunto de teste.

**É importante destacar que a diferença entre os dois modelos foi de apenas uma previsão correta, portanto não representa uma superioridade expressiva do XGBoost.**

### Importância das variáveis

No modelo *XGBoost*, as variáveis que apresentaram maior importância foram:

- *`blueGoldDiff`* (0,453)
- *`blueExperienceDiff`* (0,222)
- *`blueDragons`* (0,084)
- *`blueTotalGold`* (0,034)

De maneira geral, as diferenças de ouro e experiência entre as equipes tiveram destaque nas previsões, demonstrando a relevância das vantagens econômicas e de progressão dos campeões durante o início da partida.

**É importante ressaltar que a importância de uma variável nas previsões não significa necessariamente que ela seja uma causa direta da vitória ou derrota.**

---

## 📊 *Dashboard — Power BI*

Foi desenvolvido um *dashboard* interativo no *Power BI* para apresentar os principais resultados da análise exploratória e da modelagem.

O *dashboard* está organizado em quatro páginas:

<h3 align='center'>1. Apresentação da base de dados: visão geral do conjunto de dados e distribuição da variável-alvo.</h3>

![Apresentação da base de dados](images/powerbi/pbi_1.png)

<h3 align='center'>2. Distribuição e valores extremos: análise da distribuição de abates, assistências e mortes.</h3>

![Distribuição e valores extremos](images/powerbi/pbi_2.png)

<h3 align='center'>3. Indicadores de desempenho: comparação entre vitórias e derrotas.</h3>

![Indicadores de desempenho](images/powerbi/pbi_3.png)

<h3 align='center'>4. Desempenho do modelo XGBoost:  apresentação das métricas e dos resultados do modelo escolhido (XGBoost).</h3>

![Desempenho do XGBoost](images/powerbi/pbi_4.png)


[Link - Dashboard](https://app.powerbi.com/links/vYtdhxAiAB?ctid=cf72e2bd-7a2b-4783-bdeb-39d57b07f76f&pbi_source=linkShare)
---

## 📽️ Apresentação do Projeto — PowerPoint

Também foi desenvolvida uma apresentação em *PowerPoint* com o objetivo de ilustrar as principais etapas do projeto, desde o entendimento da base de dados e a análise exploratória até a modelagem, os resultados e as limitações identificadas.

A apresentação reúne os principais *insights*, a comparação entre os modelos desenvolvidos e uma visão geral do *dashboard* criado no *Power BI*.

[Link - Apresentação](https://1drv.ms/p/c/4c56257a4f07aeec/IQDNFrQ0cBAXSp-IoRzW7TT3AdvajE8Fvya5V8W0upWB4iE?e=7af2OD)
---

## 📚 Bibliotecas utilizadas

```python
# Manipulação dos Dados
import pandas as pd
import numpy as np

# Visualização dos Gráficos
import seaborn as sns
import matplotlib.pyplot as plt

# Modelos
from xgboost import XGBClassifier
from sklearn.svm import LinearSVC
from sklearn.ensemble import RandomForestClassifier, VotingClassifier
from sklearn.linear_model import LogisticRegression

# Tratamento dos Dados e Probabilidades
from sklearn.calibration import CalibratedClassifierCV
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler

# Métricas de Avaliação
from sklearn.metrics import (
    classification_report, 
    roc_curve, 
    roc_auc_score, 
    confusion_matrix, ConfusionMatrixDisplay
)

# Melhoria de Hiperparâmetros e Separação em Treino e Teste
from sklearn.model_selection import (
    StratifiedKFold, 
    RandomizedSearchCV,
    cross_val_score, 
    train_test_split
)
from scipy.stats import randint

# Importância das Variáveis
from sklearn.inspection import permutation_importance
```

---

## 📁 Estrutura do repositório

```text
📂 Projeto_Predicao_Vitorias_LoL/
|
├── data/
│   ├── dashboard_win_xgboost.csv     # Base utilizada no PowerBI
│   ├── LOL_RANKED_WIN_ptbr.csv       # Base utilizada no PowerBI
│   └── LOL_RANKED_WIN.csv            # Base utilizada no Projeto
│
├── documentation/
│   └── Documentation.pdf
│
├── images/
│   ├── graphics/
│       ├── bar_drag_herald_tow_first.png
│       ├── bar_gold_xp.png
│       ├── bar_kills_deaths_assist.png
│       └── bar_minions.png
│       ├── boxplot.png
│       ├── histogram.png
│       └── pie.png
│   └── powerbi/
│       ├── pbi_1.png
│       ├── pbi_2.png
│       ├── pbi_3.png
│       └── pbi_4.png
|
├── notebooks/
│   ├── Projeto_LoL.ipynb
│   └── Translation.ipynb
│
├── powerbi/
│   └── Projeto_LoL.pbix
│
├── presentation/
│   ├── Projeto_LoL_PP.pdf
│   └── Projeto_LoL_PP.pptx
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 Como executar o projeto

1. Clone este repositório:

```bash
git clone https://github.com/TierryW/Projeto_Predicao_Vitorias_LoL.git
```

2. Acesse a pasta do projeto:

```bash
cd Projeto_Predicao_Vitorias_LoL
```

3. Crie um ambiente virtual:

```bash
python -m venv venv
```

4. Ative o ambiente virtual:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

5. Instale as dependências:

```bash
pip install -r requirements.txt
```

6. Abra o *Jupyter Notebook*:

```bash
jupyter notebook
```

**Abra a pasta *`notebook`* contendo o `Projeto_LoL.ipynb` e execute as células para reproduzir a análise exploratória, a preparação dos dados, o treinamento dos modelos e a avaliação dos resultados.**

> **Observação:** o arquivo `LOL_RANKED_WIN.csv` deve estar no diretório esperado pelo código.

---

## ✔️ Considerações Finais e Limitações do projeto

<div style="text-align: justify">

Um aprendizado importante deste projeto foi a necessidade de testar diferentes modelos, algoritmos e métodos de avaliação antes de definir a melhor abordagem para o problema. Cada algoritmo apresenta características próprias e pode identificar diferentes padrões nos dados, fazendo com que um modelo apresente resultados ligeiramente diferentes em determinadas métricas. A comparação entre <em>Logistic Regression</em>, <em>Random Forest</em>, <em>XGBoost</em>, <em>LinearSVC</em> e as combinações utilizando <em>VotingClassifier</em> permitiu compreender essas diferenças e identificar as vantagens e limitações de cada abordagem. Além disso, a utilização da validação cruzada, otimização de hiperparâmetros, análise da importância das variáveis e diferentes métricas de avaliação contribuíram para uma análise mais completa e uma escolha final fundamentada.

</div>

<div style="text-align: justify">

Uma limitação importante está relacionada ao fato de que a base utiliza indicadores de um momento específico da partida, aproximadamente aos 10 minutos. No <em>League of Legends</em>, alguns campeões apresentam maior força no início do jogo, enquanto outros se tornam mais poderosos conforme acumulam ouro, experiência e itens. Dessa forma, uma equipe que apresenta indicadores inferiores inicialmente ainda pode possuir uma composição favorável para vencer nas etapas posteriores. Além disso, a base não contempla informações como identidade dos campeões, habilidades individuais, estratégias e coordenação entre os jogadores.

</div>

<div style="text-align: justify">

Outra limitação está relacionada à generalização dos resultados, uma vez que os dados foram obtidos de uma base específica de partidas ranqueadas. O desempenho dos modelos pode variar em outros níveis competitivos, regiões e versões do jogo, especialmente devido às atualizações e mudanças de balanceamento dos campeões e itens.

</div>

<div style="text-align: justify">

**Portanto, os resultados devem ser interpretados como estimativas baseadas nos indicadores disponíveis, e não como uma garantia do resultado final da partida.** Mesmo apresentando aproximadamente 73% de acurácia, os modelos ainda cometem erros de classificação, demonstrando que existem outros fatores que influenciam o desfecho de uma partida.

</div>

---

## Documentações

- [ColumnTransformer](https://scikit-learn.ru/stable/modules/generated/sklearn.compose.ColumnTransformer.html)
- [CalibratedClassifierCV](https://scikit-learn.org/stable/modules/generated/sklearn.calibration.CalibratedClassifierCV.html)
- [LinearSVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.LinearSVC.html)
- [Permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html)
- [Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html)
- [RandomForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [SimpleImputer](https://scikit-learn.org/stable/modules/generated/sklearn.impute.SimpleImputer.html)
- [VotingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.VotingClassifier.html)
- [XGBoost](https://xgboost.readthedocs.io/en/stable/parameter.html)

---

### Obrigado pela atenção!!   =)

