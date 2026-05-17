# 📊 Dashboard de Inteligência de Mercado (Exemplo)

Este projeto consiste em um painel estratégico desenvolvido para analisar métricas complexas de desempenho, otimização de vendas e comportamento de mercado.

## 📸 Visualização do Dashboard

![Página Principal](images/print_pagina_1.png)
*Legenda: Tela principal focada em KPIs de faturamento e margem de lucro.*

![Página de Detalhes](images/print_pagina_2.png)
*Legenda: Análise granular de performance por região e categoria.*

## 🛠️ Etapas de Desenvolvimento

1. **ETL (Extração, Transformação e Carga):**
   * Conexão com bases de dados via Excel/SQL.
   * Limpeza de dados, tratamento de valores nulos e tipagem de colunas utilizando o **Power Query** (M Language).
2. **Modelagem de Dados:**
   * Construção de um modelo dimensional utilizando a arquitetura **Star Schema** (Tabelas Fato e Dimensão).
   * Criação de uma tabela de calendário (`dCalendario`) robusta para análises de inteligência temporal.
3. **Cálculos e Métricas (DAX):**
   * Criação de medidas para cálculo de acumulados anuais (YTD), crescimento ano a ano (YoY %) e médias móveis.

## 🚀 Principais Insights Gerados
* Identificação de uma sazonalidade de queda de 15% nas vendas no terceiro trimestre.
* Descoberta de que 30% das filiais concentravam 70% da margem de lucro operacional.
