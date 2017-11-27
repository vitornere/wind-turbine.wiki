# Ambiente de desenvolvimento Mobile

Esta secção descreve os requisitos e tecnologias necessários para a implantação do ambiente de desenvolvimento da nossa API.

## Tecnologias necessárias.
* [Node](https://nodejs.org/en/download/) Latest LTS Version: 8.9.1 (includes npm 5.5.1).
* [Ionic 2](https://ionicframework.com/getting-started/) ou superior.

### Instalação de maquina virtual python mo Linux.
1. `$ sudo apt-get install python3 python3-pip`
2. `$ pip install virtualenvwrapper`
3. `$ export WORKON_HOME=~/Envs`
4. `$ mkdir -p $WORKON_HOME`
5. `$ source /usr/local/bin/virtualenvwrapper.sh`
6. `$ mkvirtualenv turbine`

### Instalando os requisitos.
1. `(turbine)$ git clone https://github.com/vitornere/wind-turbine.git`
2. `(turbine)$ cd /wind-turbine/api/src/`
3. `(turbine) wind-turbine/api/src$ pip install -r config/requirements.dev.txt` 

Pronto seu sistema já esta pronto para o desenvolvimento.
# Gerar o deploy.
## Tecnologias necessárias.
1. Docker

### Instalação do docker
1. Instalar a ultima versão estável do [Docker CE](https://docs.docker.com/engine/installation/linux/docker-ce/debian/), a instalação varia de acordo com o sistema Operacional, siga as instruções de acordo com o seu SO.

Subir os contêineres gerados pelo _Docker Compose_.
1. `(env1)$ cd /wind-turbine/api$`
2. `(env1)wind-turbine/api$ docker-compose up -d`
Pronto você pode acessar a api na porta 8000 do seu host.

