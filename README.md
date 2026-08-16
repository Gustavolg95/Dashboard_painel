# TechVarejo · Painel Comercial

Dashboard de BI interativo para um varejo fictício de eletrônicos, construído a partir de dados sintéticos — atividade acadêmica de visualização de dados.

**[▶ Abrir o dashboard (GitHub Pages)](https://SEU-USUARIO.github.io/SEU-REPOSITORIO/dashboard_techvarejo.html)**

> Troque `SEU-USUARIO` e `SEU-REPOSITORIO` pelo seu usuário e pelo nome do repositório assim que publicar (veja "Como publicar" abaixo).

[![Preview do dashboard](dashboard_techvarejo.png)](dashboard_techvarejo.html)

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `dashboard_techvarejo.html` | Dashboard interativo (HTML + CSS + JavaScript, com Chart.js via CDN). Filtro cruzado: clique em barras, fatias ou estados do mapa para filtrar todos os visuais. Os dados vêm embutidos no próprio HTML, então o arquivo funciona sozinho, sem servidor. |
| `dashboard_techvarejo.png` | Captura estática do dashboard em alta resolução, sem filtros aplicados. |
| `vendas_techvarejo.csv` | Base de dados sintética — 100 pedidos × 15 colunas (8 categóricas, 7 numéricas). |
| `vendas_techvarejo_normalizado.csv` | Mesma base com as colunas numéricas normalizadas (min-max, escala 0–1) — usada como referência para o gráfico de radar do painel. |

## Sobre os dados

Base sintética gerada para fins acadêmicos, simulando pedidos de um varejo de eletrônicos no Brasil entre setembro/2025 e agosto/2026.

**Colunas categóricas:** `id_pedido`, `data_pedido`, `uf`, `regiao`, `canal_venda`, `categoria_produto`, `forma_pagamento`, `segmento_cliente`
**Colunas numéricas:** `quantidade`, `preco_unitario`, `desconto_pct`, `receita_liquida`, `custo_total`, `tempo_entrega_dias`, `avaliacao_cliente`

Regras de negócio embutidas na geração (não é ruído aleatório uniforme):

- Sazonalidade com pico em novembro/dezembro (Black Friday e Natal)
- Concentração de receita no Sudeste (SP responde por ~30% da receita total)
- Margem estruturalmente diferente por categoria (periféricos e áudio > monitores e smart home > notebooks e smartphones)
- Prazo de entrega maior no Norte e Nordeste, com avaliação do cliente correlacionada negativamente ao prazo

## Dashboard — composição

| Painel | Visual | Por quê |
|---|---|---|
| Visão geral | 6 cartões de KPI | Leitura executiva imediata de valores únicos (receita, pedidos, ticket, margem, avaliação, entrega) |
| Evolução temporal | Combinado barras + linha | Receita (barra) e volume de pedidos (linha, eixo secundário) têm escalas incompatíveis — o eixo duplo evita distorcer qualquer uma das duas |
| Geografia | Cartograma de azulejos por UF | Todos os estados com peso visual igual, sem a distorção de área que um mapa geográfico real introduziria |
| Geografia | Radar de regiões (normalizado) | Compara 5 regiões em 5 métricas de unidades diferentes simultaneamente, possível graças à normalização min-max |
| Mix comercial | Barras horizontais (categoria) | Ranking de magnitude entre classes nominais, com espaço para rótulos longos |
| Mix comercial | Rosca (canal) | Composição parte-do-todo, 4 categorias |
| Mix comercial | Barras verticais (pagamento) | Comparação simples entre 4 itens |
| Rentabilidade | Dispersão de bolhas | Relação contínua entre desconto e margem por pedido; tamanho = receita, cor = categoria |

## Como usar

**Localmente:** clone o repositório e abra `dashboard_techvarejo.html` direto no navegador — não precisa de servidor, build ou instalação.

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd SEU-REPOSITORIO
# dê duplo clique em dashboard_techvarejo.html, ou:
open dashboard_techvarejo.html      # macOS
xdg-open dashboard_techvarejo.html  # Linux
start dashboard_techvarejo.html     # Windows (cmd)
```

**Publicado (GitHub Pages):** acesse o link no topo deste README depois de seguir os passos de publicação abaixo.

## Licença dos dados

Dados 100% sintéticos, gerados para fins acadêmicos. Nenhuma informação real de clientes, pedidos ou empresas.
