```BASH
cd /apps/ciner/app/current

crontab -r

RAILS_ENV=production bundle exec rake db:drop db:create db:migrate DISABLE_DATABASE_ENVIRONMENT_CHECK=1

mysql -u root -p'3chzSMys' ciner < ~/ciner_FINAL_2017-02-18_13.22.07.sql

RAILS_ENV=production bundle exec rake db:seed

RAILS_ENV=production bundle exec whenever --update-crontab

crontab -l

```