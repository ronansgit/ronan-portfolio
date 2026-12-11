# Controle de Projetos & Desempenho

*Projeto autoral de análise de dados e monitoramento em Excel*


## Visão geral

Desenvolvi este painel para acompanhar atividades de um quadro Kanban, reunindo informações sobre situação, carga por colaborador, tempo de conclusão e prioridade operacional dos projetos.

A análise utiliza uma base sintética de 31 atividades, com dados de janeiro a dezembro de 2025. Os nomes e os números apresentados são fictícios e não representam os resultados de uma operação real.

O objetivo foi transformar a base de atividades em uma visão que ajudasse a acompanhar o fluxo de trabalho, identificar a distribuição da carga e destacar um projeto para atenção, além de analisar o lead time das atividades concluídas.

## Como desenvolvi

- Tratei a base no Power Query, organizando cinco consultas: tAtividades, tUsuarios, tProjetos, dCalendario e Projetos_Resumo.
- Relacionei tAtividades às demais tabelas no Power Pivot, formando o modelo de dados usado nas análises.
- Desenvolvi seis medidas DAX para conclusão, situações, lead time médio e total de atividades. O cálculo de lead time médio utiliza AVERAGEX com DATEDIFF entre as datas de início e finalização.
- Construí um painel com filtros de projeto e mês, indicadores, gráficos e um projeto em destaque definido por uma regra de prioridade operacional.

Tecnologias: Excel, Power Query, Power Pivot e DAX.

## Explicação individual das imagens

### Dashboard de projetos e desempenho
![Dashboard de projetos e desempenho](./imagens/kanban-dashboard.webp)


A tela apresenta o período de janeiro a dezembro de 2025 e filtros de projetos e meses, com indicação de seleção individual ou múltipla.

No topo, os indicadores exibem 31 atividades, sendo três aguardadas, três em andamento e 25 concluídas. A conclusão geral é de 80,6% e o lead time médio das atividades concluídas é de 23 dias.

O quadro “Projeto Destaque” apresenta Implantação Sistema Interno, definido no painel pela maior prioridade operacional, considerando atividades em andamento e aguardando. A tela informa cinco atividades para esse projeto: quatro concluídas, uma em andamento e nenhuma aguardada, com 80% de conclusão.

Os gráficos mostram o status geral, a distribuição das atividades por mês, o top 5 de atividades por projeto e a distribuição por tipo de atividade. O painel também exibe a carga por colaborador: Ana Quintanilha e Marcos aparecem com 10 e 9 atividades, respectivamente, concentrando juntos 61% do total, conforme o dashboard.

Na parte inferior, há gráficos de lead time por projeto, por tipo e por atividade. Esses recortes ajudam a observar o tempo de conclusão em diferentes níveis, sem tratar os números demonstrativos como resultados de uma equipe real.

### Tratamento no power query
![Tratamento no power query](./imagens/kanban-power-query.webp)


A captura mostra o Editor do Power Query com a consulta tAtividades selecionada. À esquerda aparecem cinco consultas: tAtividades, tUsuarios, tProjetos, dCalendario e Projetos_Resumo.

A prévia de tAtividades exibe nove colunas e 31 linhas, com campos como ID, projeto, atividade, tipo de atividade, participantes, datas de início e finalização, situação e chave. A coluna de data de finalização apresenta valores vazios na prévia; a captura também mostra atividades aguardando e em andamento.

No painel de etapas aplicadas, a imagem mostra operações como alteração de tipos, remoção de linhas em branco, inserção de informações de mês e remoção de colunas. A parte inferior apresenta estatísticas e distribuição de valores da coluna selecionada. A captura documenta essa consulta e suas etapas visíveis, não o detalhamento de todas as demais.

### Relacionamentos no power pivot
![Relacionamentos no power pivot](./imagens/kanban-relacionamentos.webp)


A imagem apresenta o diagrama do modelo no Power Pivot. A tabela tAtividades está relacionada às tabelas dCalendario, tProjetos, tUsuarios e Projetos_Resumo.

No diagrama, tAtividades aparece no lado “*” das relações e as demais tabelas aparecem no lado “1”. As tabelas exibem campos de atividades, calendário, projetos, usuários e resumo dos projetos. Esse modelo relaciona as informações usadas para construir os recortes e indicadores apresentados no dashboard.

## Sobre este repositório

Este repositório reúne a documentação e as imagens selecionadas do projeto. Os arquivos completos de Excel ou Power BI não estão incluídos.
