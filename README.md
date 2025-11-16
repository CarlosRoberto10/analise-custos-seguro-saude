# 🚀 Projeto: Análise de Custos de Seguro Saúde

### 1. Visão Geral do Projeto

Este projeto realiza uma Análise Exploratória de Dados (EDA) em um conjunto de dados de custos de seguro saúde. O objetivo é investigar os principais fatores que influenciam os encargos médicos, utilizando Python e as bibliotecas Pandas, Matplotlib e Seaborn.

### 2. Ferramentas Utilizadas

* **Python**
* **Pandas:** Para manipulação e análise dos dados.
* **Matplotlib & Seaborn:** Para visualização de dados.
* **Jupyter Notebook/VS Code:** Como ambiente de desenvolvimento.

### 3. Principais Descobertas (EDA)

A análise revelou vários insights importantes sobre a precificação do seguro:

**Descoberta 1: Ser Fumante é o Fator de Maior Impacto**

O gráfico de caixas (boxplot) mostra que a mediana dos custos para fumantes é drasticamente maior do que para não fumantes.


**Descoberta 2: Custos Aumentam com a Idade (especialmente para fumantes)**

O gráfico de dispersão mostra uma clara correlação positiva entre idade e custos. No entanto, ao segmentar por fumantes (usando `hue`), vemos que o aumento é muito mais acentuado para esse grupo.


**Descoberta 3: Distribuição de Custos**

A maioria dos segurados tem custos concentrados na faixa mais baixa (até $15.000), com uma "cauda longa" de custos mais altos, muitos dos quais pertencem a fumantes.


### 4. Conclusões Finais

A análise conclui que, embora a idade e o IMC sejam fatores relevantes, o **tabagismo** é o principal impulsionador dos altos custos de seguro saúde neste conjunto de dados. Qualquer modelo de previsão de custos deve, obrigatoriamente, tratar o status de fumante como a variável mais importante.
