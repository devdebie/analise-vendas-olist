# Análise de Vendas e Perdas – E-commerce Olist

Análise de dados reais de um e-commerce brasileiro com **SQL**, **Python** e **Power BI**, com foco em faturamento, crescimento e perdas de pedidos (cancelamentos e ruptura de estoque).

Desenvolvi este projeto para aplicar análise de dados a um problema real de varejo, unindo minha formação em Economia e Gestão Financeira às ferramentas da área. Meu objetivo foi ir além dos números e responder a perguntas que importam para o negócio: de onde vem o crescimento, quanto a empresa perde e por quê.

![Painel – Visão geral](imagens/painel_visao_geral.png)

## Objetivo

Responder a perguntas de negócio de um varejista online:

- Como o faturamento evoluiu ao longo do tempo?
- O crescimento veio de mais pedidos ou de clientes gastando mais por compra?
- Quanto a empresa perde com pedidos cancelados e com ruptura de estoque?
- As perdas aumentam em períodos de pico, como a Black Friday?

## Ferramentas

- **SQL (SQLite):** consultas, JOINs entre tabelas, agregações e indicadores
- **Python (pandas):** leitura dos dados, organização e exportação dos resultados
- **Power BI:** painel com indicadores e gráficos
- **Google Colab** e **GitHub**

## Dados

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), disponível no Kaggle: cerca de 100 mil pedidos feitos entre setembro de 2016 e agosto de 2018, distribuídos em 9 tabelas (pedidos, itens, pagamentos, clientes, produtos, vendedores, avaliações, geolocalização e categorias).

O significado de cada tabela e coluna está no [dicionário de dados](dicionario_dados.md).

## Principais resultados

### Visão geral (pedidos entregues)

| Indicador | Valor |
|---|---|
| Faturamento total | R$ 15,42 milhões |
| Pedidos entregues | cerca de 96 mil |
| Ticket médio | R$ 159,86 |

### Crescimento

Comparando o primeiro ano de operação (set/16 a ago/17) com o segundo (set/17 a ago/18):

| | Ano 1 | Ano 2 | Crescimento |
|---|---|---|---|
| Pedidos | 22.264 | 74.213 | +233% |
| Faturamento | R$ 3,52 milhões | R$ 11,90 milhões | +238% |
| Ticket médio | R$ 158,12 | R$ 160,38 | +1,4% |

O crescimento veio do **aumento no volume de pedidos**. O valor gasto por compra ficou praticamente estável.

### Perdas: cancelamentos e ruptura de estoque

- **1,24% dos pedidos foram perdidos** (1.234 pedidos), somando **R$ 269.735,11** em receita não realizada.
  - Cancelados: 625 pedidos, R$ 143.255,60
  - Indisponíveis (ruptura de estoque): 609 pedidos, R$ 126.479,51
- **Black Friday:** novembro de 2017 teve o maior número de pedidos perdidos em valor absoluto, mas **não** a maior taxa de perdas. O aumento acompanhou o crescimento das vendas.
- **A taxa de perdas caiu ao longo do tempo:** de quase 10% em outubro de 2016, no início da operação, para menos de 1% em vários meses de 2018, o que indica amadurecimento da operação.
- **Frete:** o frete médio é praticamente igual entre pedidos perdidos e entregues, então não parece explicar as perdas.
- **Preço:** os itens cancelados têm preço médio cerca de 46% maior que os entregues, o que sugere que produtos mais caros são cancelados com mais frequência.
- Em **3,66% dos itens vendidos**, o frete foi maior que o preço do produto.

![Painel – Análise de perdas](imagens/painel_analise_perdas.png)

## Recomendações

1. **Aumentar o ticket médio:** combos, frete grátis acima de um valor mínimo e venda de produtos complementares, já que o crescimento até agora veio só do volume.
2. **Planejar o estoque para os picos de demanda:** a ruptura custou cerca de R$ 126 mil no período.
3. **Investigar os cancelamentos de produtos mais caros:** verificar se estão ligados a pagamento recusado, parcelamento ou prazo de entrega.
4. **Acompanhar a taxa de pedidos perdidos mês a mês** como indicador de desempenho da operação.

## Limitações

- Os pedidos indisponíveis quase não têm itens registrados, então não foi possível identificar **quais produtos** faltaram em estoque.
- Os primeiros meses de 2016 têm poucos pedidos, o que torna as taxas desses meses menos confiáveis. Meses com menos de 100 pedidos foram excluídos do gráfico da taxa de perdas.

## Próximos passos

- Analisar as perdas por categoria de produto e por região
- Relacionar o atraso na entrega com a nota de avaliação dos clientes
- Segmentar os clientes por recência, frequência e valor (RFM)

## O que aprendi

**Uma amostra pequena pode enganar.** Olhando só os 10 itens com o maior frete, concluí que nenhum produto tinha frete maior que o próprio preço. Ao ampliar para 50 linhas, encontrei vários casos, e ao contar a tabela inteira cheguei a 4.124 itens. Desde então, valido cada conclusão com o total dos dados.

**Número absoluto e taxa contam histórias diferentes.** A Black Friday de 2017 teve o maior número de pedidos perdidos, e minha primeira leitura foi que a operação tinha piorado. Quando calculei a taxa de cada mês, vi que as perdas só acompanharam o volume de vendas.

**Somar o que tem o mesmo significado para o negócio.** Separados, cancelados e indisponíveis ficavam abaixo de 1% cada. Como os dois são vendas perdidas, analisei os dois juntos, e a taxa passou de 1%.

**Um JOIN pode esconder dados sem avisar.** Ao juntar pedidos e itens, os pedidos indisponíveis quase sumiram: sobraram 7 itens de 609 pedidos. Entendi que o INNER JOIN só mantém o que tem par nas duas tabelas e passei a conferir as contagens depois de cada junção.

**Conhecer os dados antes de consultar.** No começo, confundi tabelas e colunas e perdi tempo com erros. Montar o dicionário de dados resolveu isso, e hoje é o primeiro passo que eu faria em um projeto novo.

**Cuidado com a "média das médias".** No Power BI, criei uma medida para o ticket médio (faturamento total ÷ total de pedidos), em vez de tirar a média dos tickets mensais, que daria o mesmo peso a meses com poucos e com muitos pedidos.

**Revisar o próprio trabalho.** Na revisão final, encontrei uma consulta que filtrava pelo preço quando deveria filtrar pelo frete. Corrigi e passei a reler cada consulta comparando com a pergunta que ela deveria responder.

**Ferramentas que pratiquei:**
- **SQL:** SELECT, WHERE, ORDER BY, GROUP BY, JOIN, subconsultas, CASE WHEN e funções de data
- **Python:** pandas, conexão com banco SQLite e exportação de resultados
- **Power BI:** importação de dados, medidas em DAX, filtros, temas e montagem de painel

## Estrutura do repositório

```
analise-vendas-olist/
├── README.md
├── dicionario_dados.md
├── notebooks/
│   └── analise_olist.ipynb
├── powerbi/
│   ├── painel_olist.pbix
│   └── painel_olist.pdf
└── imagens/
    ├── painel_visao_geral.png
    └── painel_analise_perdas.png
```

## Autora

**Déborah Beatriz Batista Fernandes**
[GitHub](https://github.com/devdebie)
