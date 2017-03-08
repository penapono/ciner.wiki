As configurações contidas nessas seção devem ser usadas para servidores de aplicação Rails.

As configurações são feitas de acordo com a plataforma utilizada.

## CentOS

### ~~0\. configurar o servidor como indicado em: [[Configurações básicas para qualquer tipo de servidor|server-config-default]]~~

* 0.1 ~~habilitar portas no iptables: seguinto as instruções de configuração básica, libere a porta do servidor de acordo com o uso. Servidores para uso interno, podem ser liberados para toda a rede, independente de porta. Servidores externos, devem ser liberados apenas as portas do serviço (http: 80, https: 443) e para a subrede do servidor (10.0.0.0/8, por exemplo).~~

### 1\. ~~configurar hosts caso seja servidor externo (Rackspace, por exemplo)~~
 ~~Para servidores do Rackspace, por exemplo, todos os servidores que formarão a aplicação (aplicação, database, storage, cache, etc.) devem estar mapeados. Há formas muito melhores de mapeá-los, como um DNS server. Mas, no mínimo, todas os servers devem estar mapeados em ```/etc/hosts``` com seus respectivos ip internos. Dessa forma, a configuração de um database.yml, por exemplo, apontaria para 'seuprojeto-db-01' e não para um ip específico.~~

 1.1 ~~editar ```/etc/hosts``` e inserir o alias para os outros servers (Ex:  ```10.208.129.19 seuprojeto-db-01```).~~

### 2\. [RVM](https://rvm.io/rvm/install) + Ruby
```bash
# Before any other step install mpapis public key (might need gpg2): 
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3

# RVM + Ruby: 
\curl -sSL https://get.rvm.io | bash -s stable --ruby
source /usr/local/rvm/scripts/rvm

# Adicionando o usuário da aplicação ao grupo rvm
usermod -a -G rvm ancora

# Instalação dos Pacotes
yum -y install git httpd
yum --enablerepo=remi,remi-test -y install mysql mysql-devel

# Apache
yum install -y curl-devel httpd-devel apr-devel apr-util-devel

```

### 3\. Usuário + Chave de sua aplicação

* Crie o usuário e um chave para a aplicação:
```bash
export _APP_USERNAME=ancora
ssh-keygen -t rsa -N "" -C $_APP_USERNAME -f /home/$_APP_USERNAME/.ssh/id_rsa
chown -R $_APP_USERNAME.$_APP_USERNAME /home/$_APP_USERNAME
cat /home/$_APP_USERNAME/.ssh/id_rsa.pub
```

* Será exibido o conteúdo da chave pública (/home/ancora/.ssh/id_rsa.pub). Adicione no repositório da aplicação (GitHub -> Repositório -> Settings -> [Deploy Keys](https://github.com/caiena/ancora/settings/keys))

* Faça o teste: 
```bash
 su - ancora
 ssh git@github.com
```

Deve ser possível conectar, mas o GitHub informará que não provê um shell.

### 4\. Estrutura básica da aplicação

* O nome do usuário e do local aplicação devem seguir o mesmo padrão. *root*

```bash
export _APP_USERNAME=ancora;
mkdir -p /$_APP_USERNAME/app/config
chown -R $_APP_USERNAME.$_APP_USERNAME /$_APP_USERNAME
su - $_APP_USERNAME # Logar como usuário da aplicação
```

* Configure o database da aplicação: 
```bash
vi /ancora/app/config/database.yml
```
E insira:

```yaml
production:
  adapter: mysql2
  encoding: utf8
  database: <NOME_DO_DATABASE> (i.e ancora)
  host: <SEU_PROJETO>-db-01 (i.e ancora-qa-01)
  username: <NOME_DO_USER_DATABASE> (i.e root)
  password: <STRONG_PASSWORD>
  timeout: 5000
```

* Crie o database: 

*QA*
```bash
mysql -h ancora-qa-01 -u root -p<STRONG_PASSWORD> -e 'create database ancora'
```

*Production*
```bash
mysql -h ancora-app-01 -u root -p<STRONG_PASSWORD> -e 'create database ancora'
```

*Exemplo*
```bash
mysql -h <SEU_PROJETO>-db-01 -u root -p<STRONG_PASSWORD> -e 'create database ancora'
```

### 6\. Instalar versão do ruby necessária e criar Gemset

(*root*)
```bash
rvm install ruby-2.2.4
yum install ImageMagick ImageMagick-devel
su - ancora
rvm --default use 2.2.4 #utilizar a versão atual do ruby da aplicação
rvm ruby-2.2.4 do rvm gemset create ancora #criar a gemset do projeto
rvm ruby-2.2.4@ancora do gem install bundler #utilizar a gemset do projeto
```

### 7\. Capistrano

* Fazer **deploy**

### 8\. Passenger + Apache (*root*)

* ```rvm 2.2.4@ancora do gem install passenger```

* `rvm use 2.2.4@ancora`

* `passenger-install-apache2-module`

* confome instruções do passenger, editar: ```/etc/httpd/conf.d/ancora.conf```:

```conf
LoadModule passenger_module /usr/local/rvm/gems/ruby-2.2.4@ancora/gems/passenger-5.0.23/buildout/apache2/mod_passenger.so
<IfModule mod_passenger.c>
 PassengerRoot /usr/local/rvm/gems/ruby-2.2.4@ancora/gems/passenger-5.0.23
 PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.2.4@ancora/wrappers/ruby
</IfModule>

<VirtualHost *:80>
  ServerName www.host.org.br
  DocumentRoot /ancora/app/current/public
  RailsEnv production
  <Directory /ancora/app/current/public>
    Allow from all
    #Deny from all
    #Allow from 10.183.252.1 # permitir conexões apenas do load balancer
    AllowOverride all
    Options -MultiViews

    # gzip
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE text/csv
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
    AddOutputFilterByType DEFLATE application/vnd.oasis.opendocument.spreadsheet
    AddOutputFilterByType DEFLATE application/xls
    AddOutputFilterByType DEFLATE application/json

  </Directory>

  <FilesMatch "\.(js|css|gif|png|jpg|ico)$">
    ExpiresDefault "access plus 1 week"
    SetOutputFilter Deflate
  </FilesMatch>

</VirtualHost>
```

* Reiniciar e salvar apache: ```service httpd start && chkconfig httpd on```