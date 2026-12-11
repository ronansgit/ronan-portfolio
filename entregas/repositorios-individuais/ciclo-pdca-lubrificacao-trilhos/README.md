# Ciclo PDCA 2025 · Lubrificação de Trilhos

*Projeto autoral de análise de dados em Excel*


## Visão geral

Desenvolvi este projeto para apresentar um painel gerencial do ciclo PDCA de lubrificação de trilhos. O estudo organiza informações de planejamento, execução, verificação e ação para acompanhar gastos, prioridades e status das ações ao longo de janeiro a dezembro de 2025.

O problema era reunir informações distribuídas em quatro bases e facilitar a comparação entre gasto estimado e real, a identificação das causas prioritárias e o acompanhamento das ações concluídas e em andamento.

## Como desenvolvi

- Tratei as quatro bases no Power Query.
- Relacionei as tabelas no Power Pivot pela coluna Causa.
- Utilizei medidas DAX para análises como desvio de gasto, economia ou estouro, percentual de ações concluídas no prazo e peso médio.
- Estruturei análises em tabelas dinâmicas e construí um dashboard gerencial com layout autoral para apresentar os indicadores, os gastos, as causas e o status das ações.

Tecnologias: Excel, Power Query, Power Pivot e DAX.

## Explicação individual das imagens

### Dashboard gerencial
![Dashboard gerencial](./imagens/pdca-dashboard.webp)


O dashboard apresenta uma síntese do ciclo PDCA de 2025. No topo, o painel destaca que o gasto real ficou 4% abaixo do estimado, com economia de R$ 1.350,00, e que quatro ações foram concluídas com atraso.

Os indicadores apresentam 12 ações no total: sete em andamento, uma concluída no prazo e quatro concluídas com atraso. São cinco ações concluídas, o que corresponde a 42% do total, conforme o arredondamento exibido no painel. A prioridade geral é apresentada como 7 em uma escala de 0 a 10.

O gasto estipulado foi de R$ 33.600,00 e o gasto real, de R$ 32.250,00. No gráfico mensal, março, abril e agosto aparecem acima do previsto, com desvios destacados de R$ 100, R$ 200 e R$ 50, respectivamente.

O painel também compara os gastos por tipo e por causa. Na análise por tipo, Sistema aparece como o único acima do estimado, com desvio de R$ 200. No ranking de peso das causas, Paradas de sistema e Custos operacionais aparecem no topo, ambos com peso 9.

Na parte inferior, os gráficos apresentam o desvio de gasto por causa e a distribuição das ações por status. Entre as cinco ações concluídas, uma foi concluída no prazo e quatro com atraso: 20% e 80%, respectivamente. Essa comparação usa somente as ações concluídas, enquanto o indicador de 42% usa as 12 ações como base.

### Tratamento no power query
![Tratamento no power query](./imagens/pdca-power-query.webp)


A captura mostra o Editor do Power Query com a consulta tPlanejamentos selecionada. À esquerda aparecem as quatro consultas do projeto: tAção, tVerificação, tExecução e tPlanejamentos.

Na prévia de tPlanejamentos, a imagem apresenta 12 linhas e oito colunas, incluindo causa, tipo, peso de 0 a 10, mês de execução da meta, meta de gasto, possíveis causas, mês abreviado e número do mês. A tela também mostra informações de perfil e distribuição para a coluna Tipo.

À direita, as etapas aplicadas exibidas incluem alteração de tipos, remoção de linhas em branco, inserção de primeiros caracteres, renomeação de colunas e adição de uma coluna personalizada. A captura documenta o estado e as etapas visíveis dessa consulta; não mostra, por si só, todos os detalhes das demais consultas.

### Relacionamentos no power pivot
![Relacionamentos no power pivot](./imagens/pdca-relacionamentos.webp)


A imagem mostra a exibição de diagrama do modelo no Power Pivot. A tabela tPlanejamentos aparece relacionada às tabelas tAção, tVerificação e tExecução, com a coluna Causa presente nas quatro tabelas. O projeto documenta esses relacionamentos pela causa.

No diagrama, tPlanejamentos aparece no lado “1” das relações e as outras tabelas no lado “*”. Entre os campos visíveis estão meta de gasto e gasto real em tAção; plano de ação e status em tVerificação; e ação, responsável, início e prazo em tExecução.

Essa organização reúne as diferentes etapas do ciclo em um modelo relacionado, que serve de base para as análises de gasto, prioridade e acompanhamento das ações apresentadas no dashboard.

## Sobre este repositório

Este repositório reúne a documentação e as imagens selecionadas do projeto. Os arquivos completos de Excel ou Power BI não estão incluídos.
