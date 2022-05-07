# Instalação via pacotes no CentOS

➔ Zabbix 5.0 LTS
➔ Sistema CentOS 8
➔ 2 CPU
➔ 2 GB RAM

Atualize o seu sistema:

- yum update

Desabilite o SELinux, editando o arquivo /etc/selinux/config:

- vim /etc/selinux/config

SELINUX=disabled

Para as configurações terem efeito sem a necessidade de reiniciar o servidor, execute o seguinte comando:

- setenforce 0

Agora, vamos desativar o firewall:

- systemctl stop firewalld ; systemctl disable firewalld

Agora, vamos instalar as nossas dependências necessárias:


- yum -y install wget vim


- wget http://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm

- rpm -ivh epel-release-latest-8.noarch.rpm

- rpm -i https://repo.zabbix.com/zabbix/5.0/rhel/8/x86_64/zabbix-release-5.0-1.el8.noarch.rpm

- yum install zabbix-server-mysql zabbix-web-mysql zabbix-agent zabbix-apache-conf

- rpm -ivh https://repo.mysql.com//mysql80-community-release-el8-1.noarch.rpm

- yum -y install @mysql

- systemctl start mysqld

- systemctl enable --now mysqld

- systemctl status mysqld

Agora, vamos configurar a nossa senha do root, e algumas outras configurações básicas de segurança:

- mysql_secure_installation

- mysql -uroot -p

(sem senha criada)!

mysql> create database zabbix character set utf8 collate utf8_bin;

mysql> create user 'zabbix'@'localhost' identified by 'zabbix';

mysql> grant all privileges on zabbix.* to 'zabbix'@'localhost';

mysql> quit;

Agora precisamos configurar a base de dados do Zabbix no MySQL e importar os schemas em nosso BD:

- zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix 

Vamos ativar os serviços do Zabbix no CentOS 

Agora editamos o arquivo de configuração

- nano /etc/zabbix/zabbix_server.conf

DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=zabbix

Já instalamos a base de dados e do servidor Zabbix. O próximo passo é configurar e instalar a interface web.

- vim /etc/php-fpm.d/zabbix.conf

php_value date.timezone America/Sao_Paulo

Agora, vamos dar um restart em todos os serviços:

- systemctl restart zabbix-server zabbix-agent httpd

- systemctl enable zabbix-server zabbix-agent httpd


# Instalação via pacotes no Ubuntu Server

Pré-requesitos:

➔ Sistema Linux Ubuntu Server 20.04 LTS (ou superior)
➔ 2 CPU
➔ 2 GB RAM

Link do repositório:

http://repo.zabbix.com/zabbix/5.0/ubuntu/pool/main/z/zabbix-release/

Instalação:

- add-apt-repository multiverse
- apt update

- cd /usr/src

- wget http://repo.zabbix.com/zabbix/5.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_5.0-1%2Bfocal_all.deb

- dpkg -i zabbix-*

Instalação:

- apt-get update 

- apt-get install zabbix-server-mysql zabbix-frontend-php zabbix-agent zabbix-get php-mbstring php-bcmath zabbix-apache-conf

** [Correção de Bug] **

Temos que instalar o MariaDB a parte, pois há um bug nos repositórios do Zabbix que não permite a instalação.

- sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'

- sudo add-apt-repository 'deb [arch=amd64] http://mariadb.mirror.globo.tech/repo/10.5/ubuntu focal main'

- sudo apt update

- sudo apt install mariadb-server mariadb-client

- Sua senha de acesso ao BD será de seu usuário root, pois nessa versão eles usam o MariaDB no lugar do MySQL.

Instalação do MariaDB:

- mysql -uroot -p

mysql> create database zabbix character set utf8 collate utf8_bin;

mysql> grant all privileges on zabbix.* to zabbix@localhost identified by 'zabbix';

mysql> quit;

- zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix

A senha é: zabbix

- nano /etc/zabbix/zabbix_server.conf

DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=zabbix

- nano /etc/apache2/conf-available/zabbix.conf

- Descomentar a seguinte linha:

- php_value date.timezone Europe/Riga

- Alterar para:

- php_value date.timezone America/Sao_Paulo

Agora, vamos dar um restart em todos os serviços:

- systemctl restart zabbix-server zabbix-agent apache2

- systemctl enable zabbix-server zabbix-agent apache2

- systemctl status zabbix-server zabbix-agent apache2

Acessar interface Web:

http://<IP_do_host>/zabbix

Login: Admin (com A maiúsculo)

Senha: zabbix


# Script de Instalação Fácil em Sistemas Debian 10

Nessa aula, vamos usar o Debian 10 para fazer a instalação
do Zabbix Server 5. A nossa configuração é a seguinte:

➔ Debian 10
➔ Zabbix 5.x LTS
➔ Banco de dados MySQL 8
➔ Script de instalação fácil com apenas um comando

Vamos baixar o nosso arquivo de instalação chamado de install.sh e rodar com esse comando:

- wget https://raw.githubusercontent.com/andersonvixx/manual/main/Scripts/installdebian10zb5.sh ; bash installdebian10zb5.sh

Com esse script, ele vai fazer TODA a instalação do seu Zabbix Server, Agent, e todas as outras configurações de modo fácil e descomplicado.

A senha do root do MySQL deve ser o: Senha123! 

A senha do usuário zabbix é o: Z@bbix123

Depois de instalar é só nevegar no IP de sua máquina e entrar no diretório do Zabbix para acessar o seu sistema.

# Mudar o idioma da interface Web do Zabbix

- locale -a

- cat /usr/share/i18n/SUPPORTED

- locale-gen pt_BR.UTF-8

- dpkg-reconfigure locales

- systemctl restart apache2

# Instalando e usando o Grafana no Zabbix

https://grafana.com/

http://play.grafana-zabbix.org/ 

https://grafana.com/grafana/download?platform=linux

- wget https://dl.grafana.com/oss/release/grafana_7.1.2_amd64.deb 

- apt-get install -y adduser libfontconfig

- dpkg -i grafana_*_amd64.deb

Inicie o Grafana com o comando abaixo:

- sudo /bin/systemctl daemon-reload
- sudo /bin/systemctl enable grafana-server

- sudo /bin/systemctl start grafana-server

- grafana-cli plugins list-remote

- grafana-cli plugins list-remote | grep zabbix

- grafana-cli plugins install alexanderzobnin-zabbix-app

- service grafana-server restart

Entre no Grafana na URL 

http://IP-SERVIDOR:3000 

O usuário é "admin" e a senha padrão é "admin".

Name: Zabbix

Type: Zabbix

URL: http://IP-Servidor/zabbix/api_jsonrpc.php

Access : Server (default)

Vá em "Zabbix API details":

Username: Admin

Password: zabbix

Trends: Marcado


# Enviar Notificações pelo Telegram

- Antes de mais nada, precisamos criar um Bot em nosso Telegram e pegar o seu token:

- Veja mais no link abaixo para ver como criar um bot:

http://web.archive.org/web/20170504031935/https://blog.rodrigolira.net/2015/07/07/criando-um-bot-do-telegram-1/

- Depois de criar, execute esses comandos:

/newbot

/start @testebot

- Execute o comando no terminal de seu Linux:

curl "https://api.telegram.org/bot<TOKEN>/getUpdates"

- Vamos instalar todas as dependências necessárias em seu sistema:

#Ubuntu/Debian:

- apt-get install python3-pip

- CentOS/RHEL:

yum install python3-pip

- Agora, vamos instalar o programa:

pip3 install pyTelegramBotAPI

- Agora, vamos criar o nosso arquivo de configuração com o Token de nosso bot:

vim /usr/lib/zabbix/alertscripts/telegram.sh

============================================================

#!/usr/bin/env python3
 
import telebot,sys
 
BOT_TOKEN='TOKENAQUI'
DESTINATION=sys.argv[1]
SUBJECT=sys.argv[2]
MESSAGE=sys.argv[3]
 
MESSAGE = MESSAGE.replace('/n','\n')
tb = telebot.TeleBot(BOT_TOKEN)
tb.send_message(DESTINATION,SUBJECT + '\n' + MESSAGE)

===========================================================

- Depois deixe ele de modo executavel:

chmod +x telegram.sh
chown -R zabbix telegram.sh

- Depois mande uma mensagem para o bot com esse comando dentro do grupo já cadastrado o seu bot:

/start@testezabbix_bot

- E pege o ID dele pelo comando do curl

- Depois faça o teste enviando uma msg:

./telegram.sh <ID_USER> Teste Mensagem

- Agora temos que cadastrar esse script em nosso Zabbix com esses parâmetros em tipos de mídia:

{ALERT.SENDTO}
{ALERT.SUBJECT}
{ALERT.MESSAGE}

- Links de referência:

https://github.com/eternnoir/pyTelegramBotAPI
https://pypi.python.org/pypi/pyTelegramBotAPI/3.6.0

``














