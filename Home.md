A aplicação possui o propósito de facilitar a aquisição e monitoramento dos dados gerados pelo aerogerador, sendo que estes dados e suas respectivas métricas são:

* Velocidade do vento em metros por segundo.
* Corrente em amperes.
* Tensão elétrica em volts.
* Potência em Watts.

Com a aplicação o usuário poderá realizar um monitoramento completo sobre estes dados, como comparar um destes dados em dois períodos de tempo, realizar o download de um intervalo qualquer, visualizar os dados em tempo real, filtrar somente os dados que o usuário queira visualizar, dentre outras funcionalidades, nas quais serão descritas com maior detalhe na [Seção de Requisitos](https://github.com/vitornere/wind-turbine/wiki/Requisitos).

### Solução de Software

Duas aplicações, uma mobile utilizando Ionic e outra Web utilizando Angular, estas aplicações somente exibem os dados de acordo com os requisitos estabelecidos nos requisitos, o processamento dos dados deve ser realizado na API, como filtragem em um intervalo de tempo e persistência no banco, e através da arquitetura tais dados são enviados para quando solicitados para a aplicação referente, web ou mobile.

Os dados são adquiridos utilizando sensores de fabricação caseira desenvolvidos pelos alunos de Eletrônica pertencentes a equipe. Estes sensores coletam os dados e enviam para um MSP430, que realiza o processamento necessário e envia os mesmos para a API, que realiza a persistência dos mesmos, o diagrama de pacotes, localizado na [Seção de Arquitetura e Tecnologias](https://github.com/vitornere/wind-turbine/wiki/Arquitetura-e-Tecnologias), exemplifica visualmente como é realizado essa comunicação.

