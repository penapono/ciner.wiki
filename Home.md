# Welcome to the ciner wiki!
# Basic Setup

## Preparação do Ambiente de Desenvolvimento

``` BASH
rvm install ruby-2.5.1
rvm use 2.5.1
rvm use 2.5.1 gemset create ciner
rvm use 2.5.1@ciner
gem install bundler
sudo apt-get update
sudo apt-get install -y libmagickcore-dev
sudo apt-get install -y libmagickwand-dev
bundle install
```

## Banco de Dados da Aplicação

### database.yml (Arquivo de configuração do Banco de Dados)

#### Desenvolvimento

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

#### Produção

```YAML
production:
  adapter: mysql2
  encoding: utf8
  database: ciner
  username: root
  password: 3chzSMys
  timeout: 5000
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

### Production -> Development

```bash

mysqldump -h"45.55.81.37" -u root -p'3chzSMys' ciner > ~/projects/pnaponoceno/ciner/dump.sql &

rake db:drop DISABLE_DATABASE_ENVIRONMENT_CHECK=1

rake db:create

mysql -u root ciner_development < dump.sql

rake db:migrate 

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

Visit.where(action: 'show').where("controller like ?", "%serie%").each do |visit|
  visit.destroy unless Serie.where(id: visit.resource_id).any?
end

Visit.where(action: 'show').where("controller like ?", "%professional%").each do |visit|
  visit.destroy unless Professional.where(id: visit.resource_id).any?
end

```

