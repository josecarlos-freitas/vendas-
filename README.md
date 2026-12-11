# vendas-
# 📊 Dashboard de Análise de Vendas, Custos e Margem
<img width="959" height="515" alt="Captura de tela 2026-12-11 094130" src="https://github.com/user-attachments/assets/765c558d-4e29-4ebe-ae69-b11da348ed50" />
Projeto completo de Business Intelligence (BI) focado no acompanhamento comercial, análise de receita, custos operacionais, margem de lucro e desempenho de supervisores e linhas de produtos.

## 🔄 Fluxo de Dados (ETL) e Arquitetura

O projeto foi construído seguindo um pipeline estruturado de extração, tratamento e visualização:

1. **Extração:** Coleta de base de dados bruta em formato `.csv`.
2. **Tratamento (SQL):** Importação dos dados para banco de dados SQL para limpeza, padronização, tratamento de inconsistências e estruturação das tabelas.
3. **Modelagem Intermédia (Excel):** Exportação dos dados tratados para planilhas Excel como camada de preparação.
4. **Visualização e Inteligência (Power BI):** Conexão com a base tratada, criação de relacionamentos, desenvolvimento de medidas em **DAX** e construção de relatórios interativos (com versões em tema claro e escuro, além de páginas analíticas).

## 📈 Principais Indicadores (KPIs) e Visuais

- **Cartões de Resumo:** Acompanhamento direto de **Receita Total**, **Custo Total** e **Margem de Lucro**.
- **Evolução Temporal:** Gráfico de área analisando a tendência mensal de receita, custo e margem.
- **Desempenho por Supervisor:** Comparativo de participação na receita e margem gerada por cada supervisor (ex: Marta Silva e Fernando Silva).
- **Análise por Produto e Linha:** Matriz detalhada por categorias (Açúcares, Azeites, Cachaça, Cafés, Chás, Doces, etc.) e segmentação dinâmica por estado, ano, mês e vendedor.
- **Parâmetros Dinâmicos:** Alternância interativa de métricas entre Custo, Margem e Receita diretamente nos visuais.

## 🛠️ Ferramentas e Tecnologias

- **SQL:** Tratamento, limpeza e manipulação dos dados brutos.
- **Microsoft Excel:** Estruturação intermediária da base exportada.
- **Power BI:** Modelagem de dados, criação de medidas calculadas com **DAX**, uso de parâmetros de campo e design de dashboard.
- • E nesse tema também usei o Figma, uma ferramenta extraordinária para design.





