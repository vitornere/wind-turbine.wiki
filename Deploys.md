# Deploys

## API
Com relação ao deploy da aplicação, foi configurado três imagens sendo elas:
### Images
* nginx:latest
* postgres:latest
* E consequentemente um `build .` da aplicação em si.

Basicamente como pode ser observado no [docker-compose](https://github.com/vitornere/wind-turbine/blob/devel/api/docker-compose.yml), uiliza-se uma imagem do `nginx `para servir as _urls_ da API na porta 8000 do computador, utilizando a seguinte configuração para o [nginx](https://github.com/vitornere/wind-turbine/tree/devel/api/config/nginx) e indicamos a ligação com o contêiner responsável pelos dados da API.

Para o _build_ da api, utilizamos o seguinte comando `command: bash -c "python manage.py makemigrations && python manage.py migrate && gunicorn wind_turbine.wsgi -b 0.0.0.0:8000"` responsável por realizar as migrações e indicar a configurar o wsgi (Web Server Gateway Interface) o qual é responsável pela comunicação entre o _nginx_ e o _django_, espelhamos a pasta 'src' para o container, e consequentemente realizarmos a ligação com o contêiner do banco de dados. 

Para a persistência dos dados utilizamos o _postgres_, utilizamos a imagem  _postgres:latest_ e criamos um container com o nome ps01.

## Web
Para o _deploy_ da aplicação _web_ utilizamos duas etapas no [Dockerfile](https://github.com/vitornere/wind-turbine/blob/devel/web/Dockerfile), na primeira etapa é criado o _build_ da aplicação _web_ e na segunda etapa é realizado a configuração em produção, esta configuração foi gerada com base no tutorial de [A. Vatsaev](https://medium.com/@avatsaev/create-efficient-angular-docker-images-with-multi-stage-builds-907e2be3008d).

### Etapa 1
Na etapa um utilizarmos a imagem node:8.1.4-alpine, que é uma imagem do node no linux alpine, é utilizada esta imagem devido a seu tamanho consideravelmente pequeno.

Copia-se os arquivos `package.json` e `package-lock.json` para o diretório raiz do contêiner, em seguida é instalado as dependências na pasta ng-app do container.

Após utiliza-se o comando `RUN $(npm bin)/ng build --prod` para gerar a _buid_ do _angular_ em modo de produção na pasta ng-app.

### Etapa 2
### Images
* node:8.1.4-alpine as builder
* nginx:1.13.3-alpine

Na etapa dois configuramos o _nginx_ para servir as páginas do angular.
Utiliza-se a imagem _nginx:1.13.3-alpine_ e copia-se as configurações definidas em [default.conf](https://github.com/vitornere/wind-turbine/blob/devel/web/nginx/default.conf) para dentro da pasta `/etc/nginx/conf.d/` do contêiner, remove-se a configuração default do _nginx_ `RUN rm -rf /usr/share/nginx/html/*`.

Movemos os arquivos gerados na etapa anterior para a pasta de exibição do `nginx 'COPY --from=builder /ng-app/dist /usr/share/nginx/html'`.

Finalmente utiliza-se o comando `CMD ["nginx", "-g", "daemon off;"]` para exibir as informações no terminal