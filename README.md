<div align="center">

# 🌫️ Qualidade do Ar — Dashboard em Power BI

![Dashboard Qualidade do Ar](dashboard-qualidade-do-ar.png)

**Análise dos poluentes PM2.5, NO2 e CO por região e ao longo do tempo (2019–2022)**

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-118DFF?style=for-the-badge&logo=powerbi&logoColor=white)
![Análise de Dados](https://img.shields.io/badge/An%C3%A1lise_de_Dados-2F81F7?style=for-the-badge)

</div>

---

## 📌 Contexto

Projeto de estudos desenvolvido durante o **bootcamp de Análise de Dados da Generation Brasil**, com o objetivo de praticar a construção de dashboards no **Power BI**: cartões de indicadores, gráficos de barras e de linhas, filtro interativo, formatação visual e criação de medida em **DAX**.

## 🎯 Objetivo

Responder, de forma visual e simples, a três perguntas:

1. Qual é o panorama geral dos poluentes no período?
2. Quais regiões são mais críticas?
3. A qualidade do ar melhorou ou piorou entre 2019 e 2022?

## 📊 O que o dashboard mostra

- **Cartões de médias gerais (2019–2022):** PM2.5 **37,36** · NO2 **43,28** · CO **0,84** *(a base não informa a unidade de medida)*
- **Gráfico de barras — "Média dos poluentes por região":** comparação entre Centro, Leste, Norte, Oeste e Sul, com valores visíveis nos rótulos
- **Gráfico de linhas — "Evolução dos poluentes de 2019 a 2022":** tendência dos três poluentes no período
- **Filtro por região:** Centro, Leste, Norte, Oeste e Sul
- **Cartão "Região mais crítica":** calculado por medida DAX direto dos dados (retorna **Sul**)
- **Plano de ação:** recomendações práticas a partir dos achados
- Cores padronizadas por poluente nos dois gráficos, para facilitar a leitura

## 🔎 Principais achados

### Médias por região (2019–2022)

| Região | PM2.5 | NO2 | CO |
| --- | ---: | ---: | ---: |
| **Sul** | **51,6** | **53,6** | **1,0** |
| Oeste | 41,4 | 48,4 | 1,0 |
| Norte | 35,8 | 37,2 | 1,0 |
| Centro | 31,6 | 43,6 | 0,8 |
| Leste | 26,4 | 33,6 | 0,4 |

### Evolução no tempo (janeiro de cada ano)

| Ano | PM2.5 | NO2 | CO |
| --- | ---: | ---: | ---: |
| 2019 | 31,0 | 40,0 | 0,6 |
| 2020 | 36,0 | 42,8 | 0,8 |
| 2021 | 41,0 | 44,6 | 1,0 |
| 2022 | 45,4 | 47,2 | 1,0 |

- 🔴 A região **Sul é a mais crítica nos três poluentes**, seguida pela região **Oeste**
- 🟢 A região **Leste tem as menores médias** nos três poluentes
- 📈 Há **tendência de piora de 2019 a 2022** nos três poluentes
- ⚠️ O **Centro é uma exceção**: PM2.5 baixo, mas NO2 alto — acima até do Norte

## 🧭 Plano de ação

1. **Intervenção prioritária nas regiões Sul e Oeste**, as mais críticas nos três poluentes
2. **Controle de emissões veiculares**, com atenção especial ao NO2 da região Centro

## 🧮 Medida DAX — Região mais crítica

O cartão de região mais crítica não é texto escrito à mão: ele é calculado dos dados com esta medida:

```dax
Região Mais Crítica =
CALCULATE(
    MAX('dados_qualidade_ar (1) (2)'[Região]),
    TOPN(
        1,
        ALL('dados_qualidade_ar (1) (2)'[Região]),
        CALCULATE(AVERAGE('dados_qualidade_ar (1) (2)'[Nível_PM2.5])),
        DESC
    )
)
```

Ela retorna a região com a **maior média de PM2.5** — neste projeto, **"Sul"**. Se os dados mudarem, o cartão se atualiza sozinho. Mais detalhes em [`medidas_dax.md`](medidas_dax.md).

## 📁 Dados utilizados

Os valores exibidos no dashboard estão resumidos nos arquivos:

- [`dados/medias_por_regiao.csv`](dados/medias_por_regiao.csv) — médias de PM2.5, NO2 e CO por região
- [`dados/evolucao_2019_2022.csv`](dados/evolucao_2019_2022.csv) — pontos da evolução dos poluentes

## ⚠️ Limitações da base

- A base cobre apenas **janeiro de 2019 a 2022** e **fevereiro de 2019** — não permite analisar sazonalidade completa
- Não há informação de **unidade de medida, município, fonte nem estações** de coleta
- Os valores são **médias**, sem os registros individuais
- Não há **limites legais de referência** para comparar os níveis encontrados

## 🛠️ Ferramentas

- **Power BI** — construção do dashboard
- **DAX** — medida de região mais crítica
- **Análise e visualização de dados** — interpretação dos achados e plano de ação

---

<div align="center">

⭐ Projeto de **Gabriel Mangueira** — analista de dados júnior em formação

Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/gabrielfonsecam/) 🤝

</div>
