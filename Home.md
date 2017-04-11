# Welcome to the ciner wiki!
# Basic Setup

## Preparação do Ambiente de Desenvolvimento

``` BASH
rvm install ruby-2.4.0
rvm use 2.4.0
rvm use 2.4.0 gemset create ciner
rvm use 2.4.0@ciner
gem install bundler
bundle install
```

## Banco de Dados da Aplicação

### database.yml (Arquivo de configuração do Banco de Dados)

``` YAML
default: &default
  adapter: mysql2
  encoding: utf8
  host: localhost
  username: root
  password:
  timeout: 5000

test:
  <<: *default
  database: ciner_test

development:
  <<: *default
  database: ciner_development

production:
  <<: *default
  database: ciner_production
```

### Criar, inicializar e popular banco inicial:

`rake db:drop db:create db:migrate db:seed`

### Depois do deploy

```bash

cd /apps/ciner/app/current

crontab -r

RAILS_ENV=production bundle exec whenever --update-crontab

crontab -l

```

### Para ZERAR a base

```bash

cd /apps/ciner/app/current

crontab -r

RAILS_ENV=production bundle exec rake db:drop db:create db:migrate DISABLE_DATABASE_ENVIRONMENT_CHECK=1

mysql -u root -p'3chzSMys' ciner < ~/ciner_FINAL_2017-02-18_13.22.07.sql

RAILS_ENV=production bundle exec rake db:seed

RAILS_ENV=production bundle exec whenever --update-crontab

crontab -l

```

### Production -> Development

```bash

mysqldump -h"45.55.81.37" -u root -p'3chzSMys' ciner > ~/projects/pnaponoceno/ciner/dump.sql &

rake db:drop db:create db:migrate DISABLE_DATABASE_ENVIRONMENT_CHECK=1

mysql -u root ciner_development < dump.sql

```

### Ver production log

```bash
tail -f /apps/ciner/app/current/log/production.log
```

### Clean visits

```RUBY
Visit.where(action: 'show').where("controller like ?", "%movies%").each do |visit|
  visit.destroy unless Movie.where(id: visit.resource_id).any?
end
```

```RUBY
Visit.where(action: 'show').where("controller like ?", "%serie%").each do |visit|
  visit.destroy unless Serie.where(id: visit.resource_id).any?
end
```

