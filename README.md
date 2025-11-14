# Relatório de Vendas – Power BI
Este projeto apresenta um relatório completo de vendas desenvolvido no Power BI, utilizando a base de dados Financials.
O objetivo é demonstrar capacidade de análise de dados, construção de dashboards e aplicação de boas práticas de visualização.

## 🚀 Objetivo do Projeto
- Criar um dashboard interativo que permita:
- Analisar vendas por produto
- Avaliar desempenho por país
- Observar lucros por segmentos
- Explorar vendas ao longo do tempo
- Visualizar distribuição geográfica de unidades vendidas
- Criar KPIs para decisões estratégicas

## 🧰 Ferramentas Utilizadas
- Power BI Desktop
- Power Query (ETL e limpeza de dados)
- Modelagem tabular com DAX
- Visualizações nativas do Power BI (mapas, gráficos, KPIs, hierarquias de data)

## 🗂️ Estrutura do Dashboard
O relatório é dividido em 3 páginas principais, cada uma com foco em um aspecto específico da análise de vendas.

### 📄 Página 1 – Relatório de Vendas por Produto
#### 🔹 Visuais presentes:
- Gráfico de Pizza – Distribuição da soma de vendas por produto
- Gráfico de Área – Contagem do preço de venda médio entre produtos
- Gráfico de Colunas Clusterizadas – Vendas por produto, ano e segmento
- Filtro hierárquico – Ano → Trimestre (Qtr 1–4)

#### 🔍 Insights possíveis:
- Produtos com maior volume de vendas
- Comparação entre segmentos como Governo, Micro Empresa, Empresa, etc.
- Sazonalidade anual e trimestral
- Produtos mais rentáveis em cada período

![Página 1](./imagens/vendas-produtos.png)

### 📄 Página 2 – Relatório de Vendas por País
#### 🔹 Visuais presentes:
##### Cards (KPIs)
- Soma total de vendas
- Máximo de unidades vendidas
- Gráfico de Pizza – Distribuição por país
- Gráfico de Barras – Vendas por país
- Gráfico de Colunas – Lucro por ano e mês

#### 🔍 Insights possíveis:
- País mais representativo em vendas
- Meses com maior lucratividade
- Comparação entre mercados (EUA, Canadá, Alemanha, França e México)
- Tendências de vendas ao longo do ano

![Página 2](./imagens/vendas-pais.png)

### 📄 Página 3 – Relatório de Vendas Global
#### 🔹 Visuais presentes:
- Gráfico de Pizza – Lucro por segmento
- Mapa com Bolhas – Distribuição de vendas e unidades por país
- Mapa Coroplético – Lucro por país em escala geográfica

![Página 3](./imagens/vendas-globais.png)

#### 🔍 Insights possíveis:
- Regiões de maior concentração de vendas
- Países com maior lucratividade
- Participação de cada segmento no lucro global

## 🧮 Principais Métricas Utilizadas
- Soma de Vendas (Sales)
- Soma de Lucro (Profit)
- Unidades Vendidas (Units Sold)
- Preço de Venda (Sale Price)
- Segmentos por cliente:
  1. Governo
  2. Micro Empresa
  3. Empresa de Médio Porte
  4. Empresa Média
  5. Canais Parceiros

### 🧹 Processos de ETL (Power Query)
- Normalização de formatos numéricos
- Limpeza de caracteres como $, ,, .
- Conversão correta de tipos (decimal, inteiro, data)
- Padronização de colunas
- Criação da coluna manual de trimestre (quando necessário)

### ▶️ Como abrir o projeto
- Instale o Power BI Desktop
- Baixe o arquivo financials.pbix disponível no repositório
- Abra o arquivo no Power BI
- Explore o relatório navegando pelas páginas

#### 📌 Resumo
Este projeto demonstra na prática como o Power BI pode transformar dados brutos em visualizações claras, objetivas e úteis para tomada de decisão.
Ele mostra domínio de ETL, DAX, visualizações e storytelling com dados — pontos fundamentais no dia a dia de um analista de dados.