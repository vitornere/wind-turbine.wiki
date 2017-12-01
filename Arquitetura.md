Esta seção descreve a arquitetura e tecnologias da aplicação responsável pelo monitoramento do aerogerador de eixo vertical desenvolvido pelos alunos de Projeto Integrador 2 da Universidade de Brasília.

Esta aplicação será disponibilizada na versão mobile para dispositivos android, e também em um website, sendo que o mesmo pode ser acessado através do domínio “aerogerador.fga”, porém este encontra-se disponível somente através de um HotSpot WI-FI na rede “aerogerador” com senha "aerogerador" que pode ser acessado próximo à bancada do Aerogerador, instalada no campus FGA da UnB. Com relação a versão mobile, esta pode ser baixada na Play Store.

# 1. Tecnologias
## 1.2 Single Page Aplication - SPA

SPA (Single Page Application) é uma modelo de desenvolvimento de aplicações Web e Mobile, trazendo como principal característica menos codificação no server-side e mais no client-side, dessa forma a aplicação estará contida toda ou quase toda no cliente (dentro do navegador Web). Pode-se dizer que é praticamente uma aplicação Desktop rodando sob o navegador. [[1]](http://andremenegassi.com.br/blog/index.php/spa-single-page-application-e-restrestful-o-que-e/)

Esse modelo foi adotado devido a sua vantagem de experiência do usuário e performance, como este trabalho explora uma funcionalidade que se atualiza em tempo real, o SPA é ideal devido a apenas atualizar os valores que sofrerão mudanças recorrentes, evitando que seja perceptível o refresh da tela.

## 1.3 REST

É uma arquitetura baseado no protocolo de comunicação de rede [HTTP](https://tools.ietf.org/html/rfc2616), possuindo como foco uma fácil, rápida e leve comunicação entre clientes e servidores na web, utiliza-se abstrações de objetos em formato [JSON](https://www.json.org) e os métodos definidos no protocolo HTTP ( POST, GET, PUT e DELETE) realizando assim facilmente a manipulação de objetos na rede.

Esse arquitetura foi adotada devido seu simplicidade de compartilhamento de dados, por meio de uma estrutura padronizada de texto, e por utilizar o formato JSON para abstração de objetos, um formato que vem sendo cada vez mais utilizado.

## 1.4 Angular

O [angular](https://angular.io) é um framework JavaScript que simplifica a construção da interface de usuário, além do desenvolvimento de aplicações client-side diferenciadas, sejam elas para a web, mobile ou desktop. [[3]](https://www.devmedia.com.br/guia/mongodb-express-angular-e-node-js/34007)

Esse framework foi adotado devido por ele ser SPA e por ser uma plataforma open-source, padronizada e mantida pelo Google.

## 1.5 Nginx
O [Nginx](https://www.nginx.com/resources/wiki/) é um servidor HTTP gratuito, de código aberto, conhecido por seu alto desempenho, estabilidade, conjunto de funcionalidades, configuração simples e baixo consumo de recursos.

O Nginx foi utilizado para subir o website e a API, por possuir uma boa compatibilidade com sistemas SPA.

## 1.6 Ionic

O [Ionic](https://ionicframework.com) é um framework open source para desenvolvimento de aplicativos móveis multiplataforma. Por meio da implementação do app utilizando tecnologias comumente utilizadas na construção do Front-end de soluções web: HTML, CSS e JavaScript. No entanto, como diferencial em relação ao framework que adota como base, o Apache Cordova, traz recursos que simplificam ainda mais o desenvolvimento e dão ao app um aspecto mais profissional.[[4]](https://www.devmedia.com.br/guia/ionic/38372)
	

Esses diferenciais estão relacionados ao conjunto de componentes visuais que pode-se utilizar para construção do front-end da solução, assim como ao fato do Ionic trazer consigo outra linguagem e framework para prover uma solução de mais alto nível em termos de código e, consequentemente, projeto, o TypeScript e o Angular. [[4]](https://www.devmedia.com.br/guia/ionic/38372)

Portanto, o ionic foi usado por utilizar o angular como core para o desenvolvimento mobile, utiliza muito das suas práticas, dessa maneira uma vez que você tem conhecimento sobre o angular e usa ionic, há um aumenta na produtividade para desenvolvimento mobile. Além disso ele possibilita o desenvolvimento de aplicativos para diversos sistemas operacionais, utilizando o mesmo código.
	
## 1.7 Python Django Rest-Framework

[Python](https://www.python.org/) é uma linguagem de propósito geral de alto nível, multi paradigma, suporta o paradigma orientado a objetos, imperativo, funcional e procedural. Possui tipagem dinâmica e uma de suas principais características é permitir a fácil leitura do código e exigir poucas linhas de código se comparado ao mesmo programa em outras linguagens. [[5]](http://www.ictea.com/cs/knowledgebase.php?action=displayarticle&id=8649&language=portuguese-pt)

O [Django Rest Framework](http://www.django-rest-framework.org) é uma biblioteca Django que viabiliza de forma simples a criação de API REST em projetos django proporcionando maior produtividade na criação das API. A API trata-se de um conjunto de rotinas e padrões estabelecidos e documentados por uma aplicação A, para que outras aplicações consigam utilizar as funcionalidades desta aplicação A, sem precisar conhecer detalhes da implementação do software. Em outras palavras, a comunicação entre aplicações e entre os usuários. [[6]](https://medium.com/grupy-rn/criando-api-rest-com-django-rest-framework-1-10-e77208f7e5b9)

## 1.8 Docker

[Docker](https://www.docker.com) é uma plataforma Open Source escrito em Go, que é uma linguagem de programação de alto desempenho desenvolvida dentro do Google, possibilita o empacotamento de uma aplicação ou ambiente inteiro dentro de um container, e a partir desse momento o ambiente inteiro torna-se portável para qualquer outro Host que contenha o Docker instalado. [[7]](https://www.mundodocker.com.br/o-que-e-docker/)

Isso reduz drasticamente o tempo de deploy de alguma infraestrutura ou até mesmo aplicação, pois não há necessidade de ajustes de ambiente para o correto funcionamento do serviço, o ambiente é sempre o mesmo, a configuração é feita uma vez e pode ser replicada quantas vezes quiser. [[7]](https://www.mundodocker.com.br/o-que-e-docker/)

## 1.9 Raspbian

O [Raspbian](https://www.raspbian.org) é um sistema operacional gratuito baseado no Debian otimizado para o hardware Raspberry Pi. Ele vem com mais de 35.000 pacotes, empacotados para fácil instalação e utilização no Raspberry Pi.

# 2. Instalação do ambiente.

No Raspberry Pi instalou-se o sistema operacional [Raspbian](https://www.raspbian.org), além dos container docker que possuem as configurações necessárias para possibilitar que tanto a API, quanto o website fiquem online.

# 3. Representação da Arquitetura

A arquitetura se baseia em dois modelos arquiteturais largamente utilizados o REST e o SPA, esta arquitetura foi escolhida pelas vantagens com relação a troca de informações, algo bem importante em uma aplicação de monitoramento de dados como esta.

Sendo que o REST foi utilizado para realizar a comunicação dos dados entre os servidor e as aplicações web e mobile, e o SPA foi utilizado para a renderização das informações no browser do usuário.


# 4. Restrições e Metas Arquiteturais
## 4.1 Restrições
| Restrição         | Descrição                                                                                                                                                                                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Client-Server     | O servidor espera pelas requisições do cliente, executa estas requests e devolve uma resposta                                                                                                                                                             |
| Stateless         | Um mesmo cliente pode mandar várias requisições para o servidor, porém, cada uma delas devem ser independentes, ou seja, toda requisição deve conter todas as informações necessárias para que o servidor consiga entendê-la e processá-la adequatamente. |
| Cacheable         | Como muitos clientes acessam um mesmo servidor, e muitas vezes requisitando os mesmos recursos, é necessário que estas respostas possam ser cacheadas, evitando processamento desnecessário e aumentando significativamente a performance.                |
| Uniform Interface | Regras para deixar um componente o mais genérico possível, o tornando muito mais fácil de ser refatorado e melhorado.                                                                                                                                     |
| Layered System    | A sua aplicação deve ser composta por camadas, e estas camadas devem ser fáceis de alterar, tanto para adicionar mais camadas, quanto para removê-las.                                                                                                    |

## 4.2 Metas
Prover uma arquitetura de sistemas para comunicação de dados entre suas partes que atenda à solução proposta e seja o mais flexível possível de forma a permitir a evolução do sistema.

# 5. Visão Lógica
## 5.1 Diagrama de Classes

 A classe de modelo, a qual foi utilizada pra representar os dados coletados pelos sensores, assim optou-se pela definição de uma única classe que foi espelhada nos três módulos existentes no projeto, sendo que nos clientes também foi criada outra classe a qual possui a finalidade de facilitar a renderização de um dado em tempo real.

![Imgur](https://i.imgur.com/Uev4EZC.jpg)

[Clique para ampliar](https://i.imgur.com/Uev4EZC.jpg)

## 5.2 Diagrama de Pacotes

![](https://i.imgur.com/0DAAEp7.png)

## 5.2.1 Descrição dos pacotes
### API
A api tem basicamente a função de salvar os dados no banco de dados e envia-los, já tratados de acordo com os critérios inserido, quando requisitado por um dos clientes. Deste modo o maior esforço foi na _View_ do _Django_ o qual recebe esta requisição e utiliza os _QuerySet_ do _Django_ para fazer a busca de acordo com os parâmetros fornecidos.

No caso foi criado três métodos todos com o mapeados com o método 'Get' do REST:
* `getLastTurbineData` : Este método é bem simples, sendo e tem a função de buscar os últimos valores coletado referentes aos dados salvo. 
* `getTurbineDataByCompleteDate` : Este método já é um pouco mais complexo, sendo capaz de receber um período de tempo, com a data de inicio e data final, e os valores selecionados, retornando assim os selecionados neste período de tempo.

* `getTurbineDataByYear` : Este método recebe dois anos como parâmetro, além do dado selecionado e retorna a média anual referente a cada ano ao longo dos meses nestes anos.

### Web
#### Models

Como descrito na secção [API](https://github.com/vitornere/wind-turbine/wiki/Arquitetura-e-Tecnologias#api) criou-se uma classe turbine data a qual refere-se ao modelo de dados do banco, a `TurbineDataModel` além de outra classe referente ao componente que renderiza os dados em tempo real, a `RealTimeTurbineModel`.]
 * `TurbineDataModel`
 * `RealTimeTurbineModel`

#### Componentes
Vale ressaltar que SPA não é MVC eo Angular é uma arquitetura orientada a componentes, ou seja cada componente deve ser independente e 'completo' de domo a ser facilmente subsistido se necessário. Deste modo para cada funcionalidade foi criado um componente associado, sendo eles:
* `turbine-data.component` : responsável pela renderização em tempo real dos dados.
* `chart.component` : responsável pela renderização do gráfico que exibe os dados em tempo real.
* `historic.component` : responsável por gerar o histórico dos dados de acordo com as datas inseridas, além dos dados especificados.
* `graphic.component.ts` : responsável por gerar um gráfico comparativo referente a dois anos, os quais são inseridos pelo usuário.

#### Services
Para realizar a comunicação entre a _API_ e os componentes o _Angular_ utiliza o conceito de _service_ e o padrão de injeção de dependência, deste modo criou-se a seguinte service, a qual é injetada em cada componente que necessita realizar a comunicação com o Servidor: 
* turbine-data.service.ts : Mantém as funções necessárias para realizar a comunicação com o Servidor.

Os métodos nesta classe são espelhados dos métodos da API, retornando um _observable_, _observable_ são definidos na biblioteca 'rxjs/Rx' e são excelentes neste tipo de consulta devido ao fato de trabalharem de modo assíncrono. Assim a classe TurbineDataService Possui os seguintes métodos:

* `getLastTurbineData(): Observable<TurbineDataModel>` Retorna o ultima TurbineDataModel registrado.
* `getTurbineDataByCompleteDate(period: String, selected_values: Array<any>, firstDate: Date, secondDate: Date): Observable<[TurbineDataModel]>` : retorna uma lista de TurbineDataModel.
* `getTurbineDataByYear(start_year: String, finish_year: String, selected_value:String): Observable<any>` : retorna um json com as médias do ano inicial `start_year` e do ano final `finish_year`.

### Mobile
O mobile utiliza a mesma arquitetura definida no web, diferenciando-se na existência de uma service a mais a `loadind-screen`, a qual possui a finalidade de gerar uma tela de carregamento enquanto o aplicativo não encontrar rede.

No mobile as _services_ são chamadas providers

## 5.3 Diagrama de Sequência

### Histórico de dados

Disponibilizado para web.

![](https://i.imgur.com/75wPeLt.png)
[Clique para ampliar](https://i.imgur.com/75wPeLt.png)

### Dados em tempo real

Disponibilizado para mobile e web.

![](https://i.imgur.com/FiXty5h.png)
[Clique para ampliar](https://i.imgur.com/FiXty5h.png)

### Comparativo de anos

Disponibilizado apenas para mobile.

![](https://i.imgur.com/uY53jMF.png)
[Clique para ampliar](https://i.imgur.com/uY53jMF.png)

# Referências

1. http://andremenegassi.com.br/blog/index.php/spa-single-page-application-e-restrestful-o-que-e/
1. https://becode.com.br/o-que-e-api-rest-e-restful/
1. https://www.devmedia.com.br/guia/mongodb-express-angular-e-node-js/34007
1. https://www.devmedia.com.br/guia/ionic/38372
1. http://www.ictea.com/cs/knowledgebase.php?action=displayarticle&id=8649&language=portuguese-pt
1. https://medium.com/grupy-rn/criando-api-rest-com-django-rest-framework-1-10-e77208f7e5b9
1. https://www.mundodocker.com.br/o-que-e-docker/
1. https://imasters.com.br/desenvolvimento/definicao-restricoes-e-beneficios-modelo-de-arquitetura-rest/?trace=1519021197&source=single