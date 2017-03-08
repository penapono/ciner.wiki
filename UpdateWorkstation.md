### Atualizar Workstation com os dados de Produção

**1. [Gerar backup de Produção] (https://github.com/caiena/ancora/wiki/ProductionBackup)**

> caso tenha dúvidas, entrar em contado com o Arquiteto

**2. Copiar o backup gerado para a workstation**

```
scp -r ancora@ancora.caiena.net:~/backup_prod/YYYYMMDD /path/to/backup/
```

**3. Drop e Create da base de dados local**

```
cd /path/to/ancora
rake db:drop
rake db:create
```

**4. Restaurar o _dump_ de produção**

```
mysql -u USER #{seu_usuario}_ancora_development < ~/path/to/backups/YYYYMMDD/dump.sql
Ex.: mysql -u root dbernucio_ancora_development...
```

**5. Copiar arquivos de uploads do backup de produção**

```
cp -r ~/path/to/backups/YYYYMMDD/uploads public/
```

**6. Rodar as _migrations_ necessárias e os usuários necessários**

```
rake db:migrate db:create_eassis db:create_purgal
```

**7. Executar rakes referentes ao sprint (_quando necessário_)**
* [Sprint Changes](https://github.com/caiena/ancora/wiki/sprint-changes)

**8. Execute a atualização da `crontab` caso os jobs tenham sido atualizados**
```
whenever --update-crontab
``` 
_Para verificar se os jobs foram atualizados, utilize o comando `crontab -l` diretamente no console_

---


[Production Backup] (https://github.com/caiena/ancora/wiki/ProductionBackup)

[Update QA with Production Backup] (https://github.com/caiena/ancora/wiki/UpdateQA)