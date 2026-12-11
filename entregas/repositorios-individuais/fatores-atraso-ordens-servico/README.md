# Fatores de Atraso em Ordens de Serviço

*Projeto autoral de análise de dados em Excel*


## Visão geral

Desenvolvi este projeto para responder à pergunta: “Quais são os principais fatores associados aos atrasos em ordens de serviço?” A análise utiliza uma base sintética de 1.400 ordens emitidas entre janeiro de 2024 e dezembro de 2025. As informações e os nomes apresentados são fictícios e não representam uma operação real.

O objetivo foi classificar as ordens por status e identificar onde as OS atrasadas em aberto se concentram, considerando mês, técnico, serviço, cliente e motivo. Organizei as conclusões em um dashboard narrativo, com títulos que destacam os resultados e uma síntese executiva.

## Como desenvolvi

- Organizei e tratei a base no Power Query, utilizando código M para definir tipos de dados, trabalhar horários e tempos e calcular o status a partir de uma data de referência fixa.
- Criei uma tabela de calendário em M e a relacionei à base no Power Pivot.
- Desenvolvi medidas DAX para contagem distinta de chamados e cálculo dos percentuais.
- Construí o dashboard no Excel com uma apresentação guiada por Storytelling com Dados, reunindo indicadores, análises e encaminhamentos.

Tecnologias: Excel, Power Query, Power Pivot e DAX. O status foi calculado com referência em 29/10/2026, conforme a documentação do projeto no portfólio.

## Explicação individual das imagens

### Dashboard de fatores de atraso
![Dashboard de fatores de atraso](./imagens/dashboard.webp)


O dashboard destaca como foco as OS atrasadas em aberto. O gráfico mensal também apresenta uma série de OS concluídas com atraso. Os três indicadores principais mostram:

- 1.400 OS emitidas no período da base;
- 240 OS atrasadas em aberto, equivalentes a 17,1% das emitidas;
- 146 OS concluídas com atraso, equivalentes a 10,4% das emitidas.

O painel também informa que, somadas as atrasadas em aberto e as concluídas com atraso, houve 386 OS com atraso no período, ou 27,6% das emitidas. Essa soma é apresentada como contexto. As análises de concentração usam a base de 240 atrasadas em aberto; o gráfico mensal também mostra as concluídas com atraso.

O gráfico mensal destaca outubro como o mês com maior quantidade de OS atrasadas, com 28 registros. Em novembro, as conclusões com atraso atingiram seu pico, com 17 OS. A imagem não atribui esses picos a um ano específico.

Na análise por técnico, Lucas Martins e Renata Gomes aparecem com 43 e 42 registros, respectivamente: juntos, concentram 35,4% das 240 OS atrasadas em aberto. Na análise por serviço, Manutenção Corretiva lidera com 68 registros.

Entre os motivos gerais, “Aguardando validação” aparece com 37 registros e “Pendências na inspeção” com 33. Em um gráfico específico de Manutenção Corretiva, “Cliente solicitou nova visita” e “Aguardando validação” aparecem com 13 registros cada.

O dashboard também apresenta uma comparação entre clientes fictícios: Sigma Automação aparece com 19 atrasos, quatro acima da segunda colocada, Viva Condomínios, com 15. Um gráfico separado detalha os serviços associados aos atrasos da Sigma Automação; nele, Manutenção Corretiva concentra cinco registros.

Por fim, a “Resposta Executiva” reúne o principal gargalo, os motivos recorrentes e os encaminhamentos sugeridos: revisar o fluxo de validação do cliente e repriorizar a agenda dos técnicos destacados. Essas indicações são interpretações do cenário sintético, não resultados comprovados de uma intervenção.

### Base de dados bruta
![Base de dados bruta](./imagens/base-dados.webp)


A imagem mostra um trecho da tabela bruta de ordens de serviço no Excel, identificada no projeto como tblOSCrua. Ela é o ponto de partida para o tratamento e a análise apresentados no dashboard. A captura mostra apenas parte dos registros; a base completa do estudo contém 1.400 OS.

As colunas visíveis reúnem identificação da OS e do chamado, atendente, data de emissão, data e hora de início do atendimento, cliente, serviço, técnico, data de execução, previsão, custo, preço e observação.

Esses campos permitem relacionar datas e características das ordens para classificar os status e investigar a concentração dos atrasos. As observações registram situações como validação do cliente, pendências na inspeção e solicitação de nova visita. As informações são sintéticas e foram usadas para demonstrar o processo de análise.

## Sobre este repositório

Este repositório reúne a documentação e as imagens selecionadas do projeto. Os arquivos completos de Excel ou Power BI não estão incluídos.
