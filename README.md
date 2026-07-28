# 📊 Análise Exploratória de Vendas com Python

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Análise_de_dados-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Cálculos-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualização-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Gráficos-4C72B0?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

## 📌 Sobre o projeto

Este projeto apresenta uma **Análise Exploratória de Dados (EDA)** aplicada a uma base de vendas. O trabalho foi desenvolvido no Google Colab com o objetivo de transformar dados brutos em informações que apoiem a tomada de decisão.

Durante a revisão do exercício anterior, percebi que apenas executar o código não era suficiente. Por isso, aprofundei a análise, documentei as ferramentas utilizadas, expliquei as principais funções e relacionei os resultados encontrados a recomendações práticas.


## 🎯 Objetivo

- Carregar e validar um arquivo CSV;
- Conhecer a estrutura e a qualidade dos dados;
- Identificar padrões por total de vendas e dia da semana;
- Produzir visualizações com Python;
- Transformar os resultados em recomendações;


## 🗂️ Origem e conjunto de dados

O conjunto original utilizado foi o **`sales_data.csv`**, uma base didática disponibilizada para a atividade **PY-06 — Análise Exploratória de Dados**.

- **Período observado:** 1 a 10 de janeiro de 2024;
- **Quantidade de registros:** 10;
- **Colunas originais:** 5;
- **Unidade de análise:** cada linha representa uma venda.


## 📚 Bibliotecas utilizadas

| Biblioteca | Utilização no projeto |
|---|---|
| **Google Colab** | Desenvolvimento e execução do notebook na nuvem |
| **Python** | Linguagem utilizada em toda a análise |
| **Pandas** | Leitura, inspeção, transformação, agrupamento e exportação dos dados |
| **NumPy** | Cálculos condicionais, normalização e tratamento de resultados |
| **Matplotlib** | Configuração e exibição dos gráficos |
| **Seaborn** | Criação de gráficos estatísticos e aplicação do estilo visual |
| **io** | Leitura do arquivo enviado ao Colab em formato de bytes |

## 🔎 Etapas da análise

```mermaid
flowchart TD
    A["Carregamento do CSV"] --> B["Inspeção e validação"]
    B --> C["Tratamento e novos atributos"]
    C --> D["Agrupamentos e gráficos"]
    D --> E["Conclusões e exportação"]
```

| Etapa                | Código principal                                       | Descrição                                                         |
| -------------------- | ------------------------------------------------------ | ----------------------------------------------------------------- |
| **1. Preparação**    | `import pandas`, `numpy`, `matplotlib` e `seaborn`     | Importação das bibliotecas utilizadas na análise e nos gráficos.  |
| **2. Carregamento**  | `files.upload()` e `pd.read_csv()`                     | Upload e leitura do arquivo original `sales_data.csv`.            |
| **3. Inspeção**      | `shape`, `head()`, `info()` e `describe()`             | Verificação das dimensões, registros, tipos e estatísticas.       |
| **4. Qualidade**     | `isna().sum()` e `duplicated().sum()`                  | Identificação de valores ausentes e registros duplicados.         |
| **5. Tratamento**    | `pd.to_datetime()`, `astype()` e `sort_values()`       | Ajuste dos tipos e organização dos registros por data.            |
| **6. Novas colunas** | `dt.month`, `dt.day_name()` e `np.where()`             | Criação de mês, dia da semana, lucro, margem e faixa de vendas.   |
| **7. Agrupamentos**  | `groupby()`, `agg()`, `sum()` e `reindex()`            | Cálculo das vendas, custos, lucros e transações por região e dia. |
| **8. Gráficos**      | `histplot()`, `scatterplot()`, `pairplot()` e `plot()` | Criação das visualizações utilizadas na análise.                  |
| **9. Interpretação** | `max()`, `min()` e `index.tolist()`                    | Identificação dos dias com maiores e menores vendas.              |
| **10. Exportação**   | `to_csv()` e `files.download()`                        | Criação e download do arquivo analisado.                          |


## 📊 Visualização principal

<p align="center">
  <img
    src="./Imagem/vendas_por_dia_semana.png"
    alt="Gráfico de vendas totais por dia da semana"
    width="900"
  >
</p>

O gráfico facilita a comparação entre os dias: **terça-feira** aparece em verde por apresentar o maior total de vendas, enquanto **quarta-feira** e **domingo** aparecem em vermelho por estarem empatados no menor total. Os demais dias permanecem em azul.

## 📈 Principais resultados

- A base possui **10 registros**, sem valores ausentes e sem linhas duplicadas;
- O total de vendas foi de **3.250**;
- **Terça-feira** foi o dia mais forte, com **1.000** em vendas;
- **Quarta-feira** e **domingo** foram os dias mais fracos, empatados com **200** cada.

## 💡 Recomendações

1. **Aproveitar o dia mais forte:** reforçar o estoque e o atendimento nas terças-feiras, acompanhando se o padrão se mantém nas semanas seguintes.
2. **Desenvolver os dias mais fracos:** testar promoções às quartas-feiras e aos domingos e comparar o total de vendas, a quantidade de transações e o ticket médio antes e depois da ação.


## 📁 Estrutura do repositório

```text
analise-exploratoria-vendas/
├── Imagem/
│   └── vendas_por_dia_semana.png
│
├── PY_06_EDA_Vendas_Wander.ipynb
├── sales_data_analisado.csv
└── README.md
```

## ▶️ Como executar no Google Colab

1. Faça o download do notebook `PY_06_EDA_Vendas_Wander.ipynb`.
2. Acesse [Google Colab](https://colab.research.google.com/).
3. Clique em **Arquivo → Fazer upload de notebook**.
4. Selecione o arquivo `PY_06_EDA_Vendas_Wander.ipynb`.
5. Execute as células na ordem usando `Shift + Enter` ou clique em **Ambiente de execução → Executar tudo**.
6. Quando a célula de upload for executada, selecione o arquivo original `sales_data_analisado.csv`.

As bibliotecas utilizadas já estão disponíveis no Google Colab, portanto não é necessário instalá-las manualmente.

---

Projeto desenvolvido para fins de estudo, prática e construção de portfólio em **Análise de Dados**.
