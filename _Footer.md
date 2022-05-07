# Instalação do Zabbix Server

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







