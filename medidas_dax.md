# 🧮 Medidas DAX — Qualidade do Ar

## Região Mais Crítica

Medida criada no modelo semântico do Power BI para o cartão **"Região mais crítica"** do dashboard. Em vez de escrever o nome da região à mão, o cartão puxa o resultado direto dos dados.

```dax
Região Mais Crítica = CALCULATE(MAX('dados_qualidade_ar (1) (2)'[Região]), TOPN(1, ALL('dados_qualidade_ar (1) (2)'[Região]), CALCULATE(AVERAGE('dados_qualidade_ar (1) (2)'[Nível_PM2.5])), DESC))
```

### O que ela faz

- `ALL(...[Região])` lista todas as regiões, ignorando filtros do relatório
- `CALCULATE(AVERAGE(...[Nível_PM2.5]))` calcula a média de PM2.5 de cada região
- `TOPN(1, ..., DESC)` pega a região com a maior média
- `CALCULATE(MAX(...[Região]), ...)` retorna o nome dessa região

**Resultado neste projeto:** `Sul` — a região com a maior média de PM2.5 (51,6) no período 2019–2022. Se os dados forem atualizados, o cartão acompanha automaticamente.
