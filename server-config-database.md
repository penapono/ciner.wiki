As configurações contidas nessas seção devem ser usadas para servidores de bancos de dados.

As configurações são feitas de acordo com a plataforma utilizada.

## CentOS

### ~~0\. configurar o servidor como indicado em: [[Configurações básicas para qualquer tipo de servidor|server-config-default]]~~

* ~~0.1 habilitar portas no iptables: seguindo as instruções de configuração básica, libere a porta do servidor de acordo com seu uso. Servidores para uso interno podem ser liberados para toda a rede, independente de porta. Servidores externos devem ser liberados apenas as portas do serviço (mysql: 3306, pgsql: 5432) e para a subrede do servidor (10.0.0.0/8, por exemplo).~~

### ~~1\. configurar hosts caso seja servidor externo (Rackspace, por exemplo)~~
 ~~Para servidores do Rackspace, por exemplo, todos os servidores que formarão a aplicação (aplicação, database, storage, cache, etc.) devem estar mapeados. Há formas muito melhores de mapeá-los, como um DNS server. Mas, no mínimo, todas os servers devem estar mapeados em ```/etc/hosts``` com seus respectivos ip internos. Dessa forma, a configuração de um database.yml, por exemplo, apontaria para 'seuprojeto-db-01' e não para um ip específico.~~

*(no QA isso não é necessário, pois o servidor de dados e aplicação ficam na mesma máquina)*

 1.1 ~~editar ```/etc/hosts``` e inserir o alias para os outros servers (Ex:  ```10.208.129.19 seuprojeto-app-01```).~~

### 2\. habilitar repositórios com últimas versões

```bash
rpm -Uvh http://download.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm # Geral
rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm # MySQL
yum -y --enablerepo=remi,remi-test install mysql mysql-server # Instala Pacotes MySQL
```

### 3\. inicialização e usuário principal;

* 3.1 MySQL

  3.1.1 inicialização: ```service mysqld start && chkconfig mysqld on```

  3.1.2 usuário padrão
  
   **ATENÇÃO: altere o valor de _STRONG_PASSWORD antes de copiar e colar**

   ```bash
   export _STRONG_PASSWORD='<gerar em http://strongpasswordgenerator.com/>'
   /usr/bin/mysqladmin -u root password $_STRONG_PASSWORD 
   /usr/bin/mysqladmin -u root -h <seu_projeto-db-01 ou ancora-qa-01 ou ancora-db-01> password $_STRONG_PASSWORD;
   ```

  3.1.3 garantido acesso de qualquer host para usuário root

  ```bash
  /usr/bin/mysql -u root -p$_STRONG_PASSWORD mysql
  ``` 
  
  Depois de logado no mysql, execute:

  ```mysql 
  "GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '<SUA_SENHA>';"
  ```