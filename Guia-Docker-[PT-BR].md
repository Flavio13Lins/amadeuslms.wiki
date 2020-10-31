## 1. Docker
O Docker é uma plataforma de containers de software, que seriam basicamente uma maneira de se "empacotar" software em um formato que possam ser executados de maneira isolada em relação ao sistema operacional, diferente de máquinas virtuais, que acoplam um sistema operacional completo. 

Utilizamos o Docker para eliminar os problemas relacionados ao famoso caso de "funciona na minha máquina", pois sua execução independe do sistema operacional do usuário, garantindo que o sistema vai ser executado de maneira eficiente e da mesma maneira todas as vezes que alguém executá-lo.

## 1.1 Instalação do Docker:

O Docker possui um Daemon para gerenciamento de containers. Sua instalação possui uma documentação oficial e pode ser conferida nas páginas:

[Instalando Docker no Windows](https://docs.docker.com/docker-for-windows/)

[Instalando Docker no Mac OSX](https://docs.docker.com/docker-for-mac/)

[Instalando Docker no Ubuntu](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/)

## 1.2  Instalar Docker-compose

o docker-compose é o responsável pela junção e orquestramento de vários containers docker no mesmo espaço (há outros melhores, como Kubernetes mas não necessários para o nosso caso.)

Segue a lista de tutoriais de instalação:
https://docs.docker.com/compose/install/#install-compose

## 2. Preparando o ambiente

## 2.1 Baixar código-fonte do Amadeus

Para baixar o source code do Amadeus, é necessário uma conta no github e chaves SSH (por motivos de segurança). Caso você não possua uma conta no github, só criar em:

https://github.com/join


Caso você não possua chaves SSH, só seguir os tutoriais abaixo, um por um:

https://help.github.com/articles/connecting-to-github-with-ssh/

## 2.2 Setar o local_settings.py

O local_settings.py é um arquivo localizado dentro da pasta amadeus, onde também se encontra o arquivo settings.py.
**Caso ele não existe, pode criá-lo vazio mesmo**.

Nele você deve inserir as configurações dos banco de dados de desenvolvimento, segue abaixo:

`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.db.backends.postgresql',`
        `'NAME': 'postgres',`
        `'USER': 'postgres',`
        `'HOST': 'db',`
        `'PORT': 5432,`
    `}`
`}`

## 3. Executar o projeto

Foi criado um Makefile para facilitar a execução do projeto. Esse Makefile funciona normalmente no terminal do Linux e do MacOS, no Windows é necessário instalar o WSL para conseguir utilizar esse Makefile.

### 3.1 Comandos do Makefile
1. build: Utilizado para fazer o build da imagem docker do projeto
2. up: Utilizado para iniciar o projeto com as dependências do PostgreSQL e ElasticSearch, além do PGAdmin e Kibana para visualização dos dados salvos no banco
3. logs: Utilizado para ver os logs do Amadeus em execução no terminal
4. restart: Utilizado para atualizar o Amadeus em execução com o novo código alterado (Apenas para desenvolvimento)
5. bash: Utilizado para entrar no container do Amadeus em execução (Apenas para desenvolvimento)
6. ps: Utilizado para verificar a saúde dos containers do projeto
7. stop-containers: Utilizado para parar todos os containers do Amadeus que estão em execução
8. remove-containers: Utilizado para remover todos os containers do Amadeus que foram criados no computador
9. stop: Utilizado para parar todos os containers docker em execução no computador, seja eles do Amadeus ou não

### 3.1.1 Executando o projeto pela primeira vez
Dado que o código do Amadeus já foi baixado no computador, e o docker e o docker compose já estão instalados, é necessário executar apenas os seguintes comandos.
1. `make build`: Utilizado para criar a imagem docker do Amadeus
2. `make up`: Utilizado para iniciar o Amadeus e todas as suas dependências

Caso queira ver os logs gerados pelo Amadeus no terminal, é necessário executar o comando `make logs`

Para parar a execução do Amadeus no seu computador, execute o comando `make stop-containers`

### 3.1.2 Acessar o Amadeus
Fazendo esses passos, o Amadeus vai está executando na porta 8000, assim só entrar no endereço http://localhost:8000 que o Amadeus vai está online.

Caso queira ver os dados no banco do Amadeus, só entrar no endereço http://localhost:16543, pois este é o endereço que o PQAdmin está executando e onde você consegue entrar no banco de dados do Amadeus.

Para acessar os dados do ElasticSearch, é necessário entrar no Kibana, que está disponível no endereço http://localhost:5601

## 3.1.3 Amadeus em desenvolvimento
Depois que o Amadeus já está executando, caso queira fazer alguma alteração no código, é necessário executar o comando `make restart` para que esta alteração seja refletida no Amadeus que está em execução

## 3.2 Rodar o container através do docker-compose

Para rodar o container, só navegar até a pasta raiz do projeto e rodar o comando:\

`sudo docker-compose up --build .`
\
Com isso, só esperar os containers rodarem.

## 3.2.1 realizando testes básicos
Os testes que devem ser realizados são simples:
 1. Testar se a tela inicial do amadeus é mostrada no caminho **localhost:8000**
2. Logar no sistema com o usuário admin padrão: 
* 2.1 username: admin@amadeus.com
* 2.2 senha: admin

## 3.3 Guia importando e exportando

## 3.3.1 Importando container Docker do Amadeus LMS

Com o Docker instalado, é possível importar uma imagem pré-configurada do Amadeus LMS com os seguintes comandos:

Baixe a imagem diretamente do repositório do Amadeus LMS:
**Caso esteja usando windows, não é necessário o comando 'sudo' **
``` bash
sudo docker pull filipecmedeiros/amadeus:1.0
```
Execute o container:
``` bash
sudo docker run -itp 8000:80 filipecmedeiros/amadeus:1.0
```
Inicie o banco de dados Postgres e o servidor web Nginx:
``` bash
/etc/init.d/postgresql start
/etc/init.d/nginx start
``` 

Obs.: Espere até o servidor iniciar.

Execute o Amadeus:
``` bash
cd /home/amadeuslms/
gunicorn amadeus.wsgi:application
```

Para sair do docker e continuar com o Amadeus LMS executando no container só é preciso apertar crtl + p + q.

## 3.3.2 Exportando container Docker com Amadeus

Para gerar sua própria imagem do Amadeus, disponibilizamos um exemplo utilizando Ubuntu 16.04 LTS + Postgres + Nginx:

### 3.3.2.1 Preparando o container
Faça o download de uma imagem do ubuntu:
``` bash
sudo docker pull ubuntu:16.04
```
Execute o container a partir da imagem do ubuntu que acabou de ser baixada:
``` bash
sudo docker run -itp 8000:80 ubuntu:16.04
```
Antes de tudo, é necessário fazer um update para poder fazer o download de qualquer software:
``` bash
apt-get update
```
A linguagem padrão utilizada é ASC II, faça a migração para UTF-8:
``` bash
export LANG=C.UTF-8
```
Após estes passos, o container está preparado para fazer o download dos softwares e dependências
necessárias:
``` bash
apt-get install nano gettext nginx python3 python3-pip git postgresql postgresql-contrib libpq-dev
python3-dev
```
Inicie o banco de dados Postgres:
``` bash
/etc/init.d/postgresql start
```
Inicie o servidor web Nginx:
``` bash
/etc/init.d/nginx start
```
### 3.3.2.2 Preparando o banco de dados Postgres

Faça login como usuário admin do Postgres:
``` bash
su postgres
```
Crie um banco de dados:
``` bash
createdb amadeus
```
Para executar comandos SQL, utilize o comando:
```bash
psql
```
Então execute o comando para criar um usuário do Amadeus no banco de dados:
``` sql
CREATE ROLE amadeus_admin WITH LOGIN SUPERUSER PASSWORD 'amadeus';
```
Para sair, execute:
``` sql
\q
```
E em seguida, para sair do usuário Postgres:
``` bash
exit
```
### 3.3.2.3 Preparando o Amadeus
Faça o download do Amadeus a partir do repositório git:
``` bash
git clone https://github.com/amadeusproject/amadeuslms.git
```
Crie um arquivo chamado local_settings.py no diretório /amadeuslms/amadeus/ :
```bash
nano /amadeuslms/amadeus/local_settings.py
```
E adicione os valores do banco de dados que acabou de ser criado:
``` python
import os
DEBUG = True
DATABASES = {
	'default': {
	'ENGINE': 'django.db.backends.postgresql',
	'NAME': 'amadeus',
	'USER': 'amadeus_admin',
	'PASSWORD': 'amadeus',
	'HOST': '127.0.0.1',
	'PORT': '5432',
	}
}
 ```
Instale as dependências do Amadeus LMS:
``` bash
pip3 install -r requirements.txt
```
Aplique as migrações do Amadeus LMS ao banco de dados:
```bash
cd amadeuslms/
python3 manage.py migrate
```
Ative as configurações de tradução do Amadeus:
```bash 
python3 manage.py compilemessages
```
Crie o usuário Admin do Amadeus:
``` bash
python3 manage.py createsuperuser
```
### 3.3.2.4 Preparando o Nginx
Para fazer a configuração do Nginx, edite o arquivo default localizado em /etc/nginx/sitesavaliables e adicione as configurações:
``` bash
nano /etc/nginx/sites-avaliables/default
```
``` bash
upstream backend {
 server localhost:8000;
}
server {
 listen 80 default_server;
 listen 443 ssl;
 server_name _;

 root /home/amadeuslms;
 index index.html;
 charset utf-8;
 location / {
 try_files $uri @proxy_to_app;
 }
 location /uploads {
 autoindex on;
 alias /home/amadeuslms/amadeus/uploads/;
 }
 location @proxy_to_app {
 proxy_pass http://backend;
 proxy_http_version 1.1;
 proxy_set_header Upgrade $http_upgrade;
 proxy_set_header Connection "upgrade";
 proxy_set_header Host $http_host;
 }
}
```

Para executar o Amadeus LMS:
``` bash
cd /home/amadeuslms/
gunicorn amadeus.wsgi:application
```

Para sair do docker e continuar com o Amadeus LMS executando no container só é preciso apertar crtl + p + q.