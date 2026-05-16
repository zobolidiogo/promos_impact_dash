# Modelagem, DAX & Dashboard: Análise Comercial e Impacto das Promoções

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

Projeto completo de Business Intelligence desenvolvido sobre base de dados de varejo multirregional, cobrindo desde a correção do modelo relacional até a entrega de um dashboard executivo interativo com foco em performance comercial e eficiência de promoções.

---

## O Desafio

Uma empresa de varejo com operações em múltiplos países, lojas e categorias investia fortemente em promoções, mas não tinha clareza sobre:

- Quais promoções realmente funcionavam
- Quais produtos traziam mais resultado
- Se os descontos estavam impactando positivamente a receita

---

## A Solução

### Modelagem de Dados

- Revisão completa do modelo relacional fornecido
- Correção de relacionamentos incorretos entre tabelas fato e dimensões
- Ajuste nas direções de filtro para garantir consistência nas análises

### Métricas (DAX)

**Métricas principais:**
- `[Vendas Brutas]`
- `[Custo Total]`
- `[Vendas Líquidas]`
- `[Quantidade Vendida]`

**Análise de descontos:**
- `[Valor Total de Desconto]`
- `[% Desconto sobre Vendas Brutas]`

**Análise temporal:**
- `[Vendas Brutas LY]` — Last Year com inteligência de tempo
- `[% Crescimento vs LY]`

**Eficiência das promoções:**
- `[Margem]` — Vendas Líquidas – Custo
- `[% Margem]`

**Participação com controle de contexto de filtro:**
- `[% Participação por Categoria]`
- `[% Participação Total]` — ignora filtros externos via ALL()

### Segurança (RLS)

Implementação de RLS dinâmico por país na tabela `dLocalidades`, onde cada usuário visualiza apenas os dados do seu país.

---

## Resultado

### Página 1 — Showcase de Métricas

Página dedicada a expor todas as medidas DAX criadas, organizadas em três blocos:

- **Métricas Principais:** Vendas Brutas (R$ 2,6 Bi), Vendas Líquidas, Quantidade Vendida, Custo Total
- **Análise de Descontos:** Desconto Total (R$ 207,89 Mi), % Desconto, Vendas LY, % Crescimento (39,09%)
- **Eficiência de Promos:** Margem de Lucro (R$ 1,28 Bi), % Margem (53,69%), Participações com e sem filtro

### Página 2 — Dashboard Executivo

Dashboard interativo com filtros por Ano, Promoção, Categoria e País/Estado, contendo:

- Evolução das vendas brutas e líquidas ao longo do tempo (por trimestre)
- Scatter plot de eficiência: % desconto × % margem por promoção
- Treemap de participação por categoria
- Top 5 produtos mais vendidos (quantidade e vendas brutas)
- Análise do impacto dos descontos nas vendas (margem × vendas líquidas por faixa de desconto)

---

## Insights

Os dashboards permitem identificar:

- Promoções com maior desconto não necessariamente geram mais margem (scatter plot evidencia correlação negativa)
- Crescimento de 39,09% vs ano anterior com margem sustentada acima de 53%
- Computers e Cell Phones dominam participação nas vendas
- Top produtos por receita não são os mesmos por quantidade — abre espaço para decisões de mix

---

## Arquivos do Projeto

- **dash_promos.pbix** — Dashboard completo Power BI (modelo + DAX + RLS + visualizações)

---

## Tecnologias Utilizadas

- **Power BI** — Plataforma de visualização e análise
- **DAX** — 12 medidas customizadas com controle de contexto de filtro
- **RLS Dinâmico** — Segurança por país via tabela de dimensão

---

## Diferenciais do Projeto

- Correção de modelo relacional com relacionamentos incorretos
- 12 medidas DAX cobrindo temporalidade, descontos, margem e participação relativa
- Controle explícito de contexto de filtro (ALL, CALCULATE)
- RLS dinâmico implementado e funcional
- Duas páginas com propósitos distintos: showcase técnico + entrega executiva

---

## Contato

Diogo Zoboli

e-mail: zobolidiogo@gmail.com

LinkedIn: [linkedin.com/in/zobolidiogo](https://www.linkedin.com/in/zobolidiogo/)

---

Se este projeto foi útil, considere dar uma estrela no repositório! ⭐
