As configurações contidas nessas seção devem ser usadas para todos os servidores criados, independente de sua função. 
As configurações são feitas de acordo com a plataforma utilizada.

## Iniciando

Para realizar essas configurações, é necessário conectar na máquina que será configurada:

```bash
ssh root@ancora.qa.caiena.net
```
ou (*ip exemplo*)
```bash
ssh root@23.253.238.110
```

Utilizar a senha fornecida pelo administrador do Rackspace

## CentOS

### ~~0) formatação do disco~~

~~Caso seja servidor interno **NÃO** usar ext4.~~

~~Opte por ext3 para ter melhor performance pois o journaling do ext4 é lento.~~

### 1) criar o `/etc/profile.d/caiena.sh` padrão
```bash
echo "export HISTCONTROL=ignoredups 
export CLICOLOR=1 
export LSCOLORS=GxFxCxDxBxegedabagaced
export TERM='xterm-color'
export PS1='\[\e[0;33m\]\u\[\e[0m\]@\[\e[0;32m\]\h\[\e[0m\]:\[\e[0;34m\]\w\[\e[0m\]\$ '" >> /etc/profile.d/caiena.sh
```

### 2) configuração do locale:
```bash
sed -i 's/UTF-8/utf8/g' /etc/sysconfig/i18n && echo "LC_CTYPE=\"pt_BR.utf8\"" >> /etc/sysconfig/i18n
```

Caso ocorra algum erro de arquivo não encontrado, utilizar o comando abaixo:

```bash
sed -i 's/UTF-8/utf8/g' /etc/locale.conf && echo "LC_CTYPE=\"pt_BR.utf8\"" >> /etc/locale.conf
```

### 3) configuração do timezone:
```bash
rm -f /etc/localtime && ln -s /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime 
``` 

### 4) servidor de sincronização de data e hora
```bash
yum -y install ntpdate
echo 'pool.ntp.org' >> /etc/ntp/step-tickers
service ntpdate start
chkconfig ntpdate on
``` 

### 5) configuração de acesso (iptables)
 
 5.1 editar ```/etc/sysconfig/iptables```

 5.2 inserir as regras de acordo com o uso do servidor. As regras podem ser inseridas logo após a regra do SSH (a regra do SSH é algo parecido com: ```-A INPUT -m conntrack --ctstate NEW -m tcp -p tcp --dport 22 -j ACCEPT```). 

 **ATENÇAO: a ordem em que a regra do iptables é inserida é importante e a conexão pode não funcionar se a regra estiver depois de um reject, por exemplo.**

* Servidor externo para HTTP

  ```-A INPUT -p tcp -m tcp --dport 80 -j ACCEPT```

5.3 recaregar iptables: ```service iptables restart```

### 6\. configurando seu usuário e acesso SSH com chave ###
 
 6.1 adicionar grupo caiena, seu usuário e configurar a chave pública: 
 ```
  export _USERNAME=ancora
  export _USERKEY='ssh-rsa CONTEUDO_DE_SUA_CHAVE_PUBLICA QUE FICA EM ~/.ssh/id_rsa.pub, por exemplo.'
  groupadd caiena && adduser -G caiena $_USERNAME
  mkdir /home/$_USERNAME/.ssh 
  echo $_USERKEY >> /home/$_USERNAME/.ssh/authorized_keys
  chown -R $_USERNAME.$_USERNAME /home/$_USERNAME
  chmod 0700 /home/$_USERNAME/.ssh
  chmod 0600 /home/$_USERNAME/.ssh/authorized_keys
 ```

 6.2 configurar sudo: inserir ```%caiena  ALL=(ALL)       NOPASSWD: ALL``` em ```/etc/sudoers```.

Deve ser inserido na parte correta do arquivo.
Busque por ```wheel``` dentro do arquivo e coloque logo abaixo

### 7\. Criando swap (Rackspace)
Os servidores do Rackspace vem sem swap. Vamos criar o espaço:
```bash
# execute como root

# 2GB de swap
dd if=/dev/zero of=/swapfile bs=1024 count=2048k
mkswap /swapfile
swapon /swapfile
echo "
/swapfile          swap            swap    defaults        0 0
" >> /etc/fstab
```
> para verificar se funcionou, verifique se o `htop` exibe o _medidor_ `Swp`