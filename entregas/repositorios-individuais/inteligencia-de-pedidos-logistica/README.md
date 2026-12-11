# Inteligência de Pedidos · Performance Logística

*Projeto autoral de análise de dados em Power BI*


## Visão geral

Desenvolvi o projeto Inteligência de Pedidos para apresentar uma visão integrada do desempenho logístico, reunindo informações sobre pedidos, prazos e devoluções. A pergunta central do dashboard é: “Como estão os pedidos?”

O projeto utiliza dados fictícios, incluindo os dados de pedidos e veículos. Os números apresentados abaixo são demonstrativos e não representam os resultados de uma operação real. Na imagem do dashboard, o período selecionado é o ano de 2020, com todos os meses.

## Como desenvolvi

- Utilizei o Power Query para trabalhar as consultas de fretes, cadastro de veículos e metas dos indicadores.
- Estruturei no Power BI um modelo com fFretes, dVeiculo, dCalendario e dMetas.
- Reuni no painel indicadores de volume de pedidos, Order Cycle Time, On-Time, OTIF e In Full.
- Organizei visualizações de pedidos por mês, ano e estado; devoluções por estado e motivo; e pedidos no prazo e atrasados.

Tecnologias apresentadas no projeto: Power BI e Power Query.

## Explicação individual das imagens

### Capa do projeto
![Capa do projeto](./imagens/logistica-capa.webp)


A capa apresenta o projeto “Inteligência de Pedidos” na área de logística e distribuição. A composição utiliza uma imagem de caminhão, fundo escuro e elementos em tons de roxo, acompanhados do título e da identificação “Desempenho, eficiência e controle logístico”.

A imagem também resume o foco na análise de pedidos, cumprimento de prazos e devoluções. No portfólio, o botão “Acessar” faz parte da própria imagem e não é um link independente.

### Dashboard de pedidos
![Dashboard de pedidos](./imagens/logistica-dashboard.webp)


O dashboard apresenta a pergunta “Como estão os pedidos?” e indica o recorte selecionado de 2020, com todos os meses. No topo, a captura mostra:

- 8.026 pedidos e crescimento de 3,1% ao ano, conforme o painel;
- Order Cycle Time: 6,78 dias;
- On-Time: 53,0%;
- OTIF: 46,8%;
- In Full: 88,3%.

Os cartões de On-Time, OTIF e In Full também mostram comparações abaixo da meta, conforme os rótulos do próprio painel.

Na análise de pedidos por mês, a tela destaca julho como o melhor mês, com 725 pedidos, e fevereiro como o pior, com 600. Ao lado, há um gráfico de pedidos por ano, com 2019, 2020 e 2021 no eixo, e um mapa que apresenta pedidos por estado.

O quadro de devoluções informa 937 pedidos devolvidos e taxa de devolução de 11,7%. A tabela apresenta os valores exibidos para Santa Catarina (697), Paraná (238) e São Paulo (2), com as respectivas taxas por estado.

O gráfico de motivos de devolução mostra desistência do cliente (545), pedido incompleto (196), erro na nota fiscal (117) e mercadoria errada (79).

Na comparação entre pedidos no prazo e atrasados, o painel mostra 4.256 pedidos no prazo, 3.770 atrasados e taxa de atraso de 46,97%. O gráfico acompanha as duas séries ao longo dos meses.

Essas visualizações permitem examinar volume, prazo e devoluções em conjunto, respeitando o período e as informações apresentados na captura.

## Sobre este repositório

Este repositório reúne a documentação e as imagens selecionadas do projeto. Os arquivos completos de Excel ou Power BI não estão incluídos.
