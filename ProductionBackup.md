## Backup dos dados de Produção

**1. Acessar o servidor de produção**

```
ssh ancora@ancora.caiena.net
```

**2. Acessar diretório de _backups_**

```
cd ~/backup_prod
```

**3. Criar e acessar diretório para o _backup_ atual**

```
mkdir YYYYMMDD
cd YYYYMMDD
```

**4. Recuperar senha** 

```
cat /ancora/app/current/config/database.yml
```
**5. Gerar um _dump_ da base de dados**

```
No se: mysqldump -h se-db-01 -u root -p'PASSWORD' ancora > dump.sql
mysqldump -u root -p'PASSWORD' ancora > dump.sql
```
> caso não saiba onde encontrar o 'PASSWORD' entre em contado com o Arquiteto


**6. Copiar os arquivos (uploads)**

```
cp -r /ancora/app/shared/public/uploads .
```

---


[Update Workstation with Production Backup] (https://github.com/caiena/ancora/wiki/UpdateWorkstation)

[Update QA with Production Backup] (https://github.com/caiena/ancora/wiki/UpdateQA)