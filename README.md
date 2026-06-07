# Análise Logística — Dashboard de Desempenho de Entregas

Projeto completo de análise de dados logísticos cobrindo todo o pipeline: desde a limpeza de dados brutos com Python até a criação de um dashboard interativo no Power BI. O objetivo foi identificar gargalos operacionais, transportadoras problemáticas e padrões de atraso em uma operação de entregas fictícia.

---

## Perguntas respondidas

- Qual é a taxa de atraso geral da operação?
- Quais transportadoras concentram mais atrasos?
- Existe concentração geográfica nos atrasos? Quais regiões são mais problemáticas?
- Qual o volume de pedidos extraviados e como estão distribuídos?
- Existe sazonalidade no volume de pedidos ao longo do ano?

---

## Principais resultados

| Indicador | Resultado |
|---|---|
| Total de pedidos | 488 |
| Valor total movimentado | R$ 70 Mi |
| Taxa de atraso | 82,38% |
| Total de extraviados | 48 |
| Transportadora com mais atrasos | Logfast |
| Região com mais atrasos | Sul |
| Pior mês em volume | Setembro |

---

## Dashboard

![Dashboard Logístico 2024](print_dashbord_logistico_2024.png)

---

## Insights de negócio

**A operação tem um problema crítico de atraso.** Com 82,38% dos pedidos atrasados, a operação está muito abaixo do padrão aceitável para o setor logístico. Isso indica falhas sistêmicas que vão além de casos isolados.

**Logfast é a transportadora mais problemática.** Lidera em volume de atrasos com folga sobre as demais — uma renegociação de contrato ou substituição dessa transportadora teria impacto direto na taxa geral de atraso.

**Sul e Sudeste concentram os maiores volumes de atraso por região.** Apesar de serem regiões com melhor infraestrutura logística no Brasil, isso pode indicar sobrecarga operacional nessas áreas.

**48 pedidos extraviados representam prejuízo direto.** Extraviados têm custo duplo — ressarcimento ao cliente e perda da mercadoria. Identificar quais transportadoras e rotas concentram esses casos é prioritário.

**Setembro é o vale de volume do ano.** A queda acentuada em setembro pode indicar sazonalidade do negócio ou problema operacional pontual — vale investigar com dados históricos de outros anos.

---

## Pipeline do projeto

```
logistica_bruto.csv → limpeza_logistica.ipynb → logistica_limpo.csv → analise_logistica.pbix
```

**Etapas de limpeza realizadas:**
- Remoção de 12 registros duplicados
- Padronização de transportadoras (13 variações → 4 nomes corretos)
- Padronização de Status (6 variações → 4 categorias)
- Imputação de valores ausentes com mediana (Peso e Valor)
- Remoção de valores negativos em Valor_R$ (erros de sistema)
- Correção de inconsistências entre Status e datas de entrega
- Criação de colunas derivadas: Dias_Atraso, Entregue_No_Prazo, Mes_Pedido, Trimestre

**KPIs e medidas DAX criadas no Power BI:**
- Total de Pedidos
- Valor Total Movimentado
- Total Extraviados
- Taxa de Atraso

---

## Stack utilizada

- **Python 3** — linguagem principal
- **Pandas** — limpeza e transformação de dados
- **Matplotlib** — análise exploratória
- **Jupyter Notebook** — ambiente de desenvolvimento
- **Power BI Desktop** — dashboard e visualizações
- **DAX** — medidas e KPIs

---

## Como executar

```bash
git clone https://github.com/dieegomarcelo/analise-logistica.git
cd analise-logistica
pip install pandas matplotlib
jupyter notebook limpeza_logistica.ipynb
```

O arquivo `logistica_bruto.csv` já está incluído no repositório. Após rodar o notebook, abra `analise_logistica.pbix` no Power BI Desktop.

---

## Sobre o projeto

Este projeto faz parte do meu portfólio de análise de dados. Outros projetos disponíveis no [perfil do GitHub](https://github.com/dieegomarcelo).
