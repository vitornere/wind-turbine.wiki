Nesta seção listamos os requisitos definidos para a implementação do sistema, utilizando o modelo de elicitação de requisitos da metodologia ágil, com a definição de Epics, features e stories.

## Epic

* EP01 - Monitorar os dados gerados pelo aerogerador.

## Features

* F01 - Acompanhar os dados.

* F02 - Possibilitar o download dados em qualquer período existente.

## User Stories

* F01US01 - [Mobile][Web] Visualizar dados em tempo real.

Eu como usuário, quero visualizar os dados em tempo real, para que assim eu possa ter uma noção instantânea sobre o aerogerador.

**Critérios de aceitação**

A frequência de atualização deverá ser de acordo com o requisito não funcional RNF01.

* F01US02 - [Web] Visualizar gráfico dos dados em tempo real.

Eu como usuário, desejo visualizar um gráfico dos dados em tempo real, para que assim eu possa ter uma melhor noção referente ao comportamento do aerogerador.

**Critérios de aceitação**

Exibir gráfico em linha sobre todos os dados.
A frequência de atualização deverá ser de acordo com o requisito não funcional RNF01.

* F01US03 - [Mobile] Comparar dados ao longo do tempo.

Eu como usuário, desejo comparar os dados existentes em dois intervalos de tempo diferentes, para que eu posso ter uma melhor noção sobre a variação neste período.

**Critérios de aceitação**

Exibir um gráfico em linha contendo um dado específico em dois períodos de tempo fornecidos.

* F01US04 - [Mobile] Verificar valores máximos e mínimos.

Eu como usuário, quero visualizar os valores máximos e mínimos de um dado da turbina, em um determinado período de tempo, para que eu possa analisar melhor o desempenho da turbina.

**Critérios de aceitação**

Exibir as datas e os valores, máximos e mínimos, sobre um dado da turbina.

* F02US05 - [Mobile][Web] Realizar o download.

Eu como usuário, quero realizar o download dos dados em qualquer período de tempo,  para que eu possa armazenar estes dados.

**Critérios de aceitação**

Download em csv.

##  Technical Stories

* TS01 - Desenvolver containers docker da aplicação web.

Realizar a criação de um container docker, para facilitar o deploy da aplicação web. 

* TS02 - Desenvolver o container docker da API.

Realizar a criação de um container docker, para facilitar o deploy da aplicação API. 

## Requisitos não-funcionais.

* RNF01 - O sistema deve garantir a visualização em tempo real dos dados.
  * Frequência: 1 segundo

* RNF02 - O sistema deve garantir o acesso da bancada via dispositivo mobile

Apenas dispositivos android
* RNF03 - O sistema deve garantir o acesso da bancada via página WEB

Apenas próximo ao aerogerador
* RNF04 - O sistema deve garantir o download dos dados via Mobile e WEB

Dados no formato Comma-Separated Values (.csv)
* RNF05 - O sistema deve garantir o armazenamento de dados temporais obtidos pelo aerogerador

Máximo: até 16 gb de armazenamento
