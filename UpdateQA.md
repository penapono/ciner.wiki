### Atualizar QA com os dados de Produção

**1. [Gerar backup de Produção] (https://github.com/caiena/ancora/wiki/ProductionBackup)**

> caso tenha dúvidas, entrar em contado com o Arquiteto

**2. Copiar o backup gerado para o servidor de QA**

```
scp -r /path/to/backup/YYYMMDD ancora@qa.ancora.caiena.net:~/backup_prod/
```

**3. Acessar servidor de QA**

```
ssh ancora@qa.ancora.caiena.net
```

**4. Drop e Create da base de dados em QA**

```
cd /apps/ancora/app/current
RAILS_ENV=production bundle exec rake db:drop
RAILS_ENV=production bundle exec rake db:create
```

**5. Restaurar o _dump_ de produção**

```
No se: mysql -h si-db-01 -u root -p'PASSWORD' ancora < ~/backup_prod/YYYYMMDD/dump.sql
mysql -u root -p'PASSWORD' ancora < ~/backup_prod/YYYYMMDD/dump.sql
```

**6. Copiar arquivos de uploads do backup de produção**

```
cp -r ~/backup_prod/YYYYMMDD/uploads /apps/ancora/app/shared/public/
```

**7. Rodar as _migrations_ necessárias**

```
RAILS_ENV=production bundle exec rake db:migrate
```

**8. Executar rakes referentes ao sprint (_quando necessário_)**
* [Sprint Changes](https://github.com/caiena/ancora/wiki/sprint-changes)

**9. Criar usuários de teste (Eduardo Assis e Paulo Urgal) _opcional_**
```
RAILS_ENV=production bundle exec rake db:create_eassis
RAILS_ENV=production bundle exec rake db:create_purgal
```

**10. Execute a atualização da `crontab` caso os jobs tenham sido atualizados**
```
RAILS_ENV=production bundle exec whenever --update-crontab
``` 
_Para verificar se os jobs foram atualizados, utilize o comando `crontab -l` diretamente no console_

---


[Production Backup] (https://github.com/caiena/ancora/wiki/ProductionBackup)

[Update Workstation with Production Backup] (https://github.com/caiena/ancora/wiki/UpdateWorkstation)