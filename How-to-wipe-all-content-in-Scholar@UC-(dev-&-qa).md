### Purge the Fedora repository
1. Log into the appropriate Fedora server (dev or QA - **DO NOT WIPE PRODUCTION**)

1. Switch to the Tomcat user:<br />`sudo su - tomcat`

1. Stop Tomcat:<br />`/opt/tomcat/bin/shutdown.sh`

1. Delete Fedora content:<br />`rm -rf /mnt/hydra/fcrepo/data/*`

1. Wipe MySQL:<br />`mysql -u FedoraAdmin -p fcrepo`<br />Password : FedoraAdmin <br />mysql> `drop table MODESHAPE_REPOSITORY;`<br />mysql> `exit`

1. If this doesn't work you clean from rails console on one of the web servers :    require 'active_fedora/cleaner'
    ActiveFedora::Cleaner.clean!

1. Start Fedora:<br />`/mnt/hydra/fcrepo/etc/fcrepo_start.sh`

### Clear the Solr index

1. Log into the Solr server (dev or QA)

1. Clear the Solr index:<br />`curl http://localhost:8983/solr/collection1/update?commit=true -H "Content-Type: text/xml" --data-binary '<delete><query>*:*</query></delete>'`

### Purge the app's rails database
1. Log into the appropriate web server (dev or QA)

1. Switch to the scholar user:<br />`sudo su - scholar`

1. Change to the app directory:<br />`cd /srv/apps/curate_uc`

1. Set the environment for bundler:<br />`export PATH=$PATH:/srv/apps/.gem/ruby/2.7.0/bin`

1. On the QA server rails will want you to set your environment: <br />`bundle exec rake db:environment:set RAILS_ENV=production`

1. If bundler gives you a problem as the scholar user, do a `gem install --user-install bundler:1.17.3`

1. Reset and migrate the database:<br />`bundle exec rails db:drop RAILS_ENV=development` (Use `production` and `DISABLE_DATABASE_ENVIRONMENT_CHECK=1` for QA)<br />`bundle exec rails db:create RAILS_ENV=development` (Use `production` for QA)<br />`bundle exec rails db:migrate RAILS_ENV=development` (Use `production` for QA)

1. Since we are having a problem with the bundle exec rails db:create then you need to directly log in to the mysql database and create the scholar_qa table.<br /> mysql -h libitdbtest.libraries.uc.edu -u scholar -p.  The password can be found on the .env.production.local file. `create database scholar_qa;`

1. Delete the contents of the following directories:<br />`rm -rf /mnt/common/scholar-derivatives/*`<br />`rm -rf /mnt/common/scholar-public-uploads/*`<br />`rm -rf /mnt/common/scholar-riif-cache/*`<br />`rm -rf /mnt/common/scholar-temp-uploads/*`<br />`rm -rf /mnt/common/avatars/*`

1. Create the default admin set:<br />`bundle exec rails hyrax:default_admin_set:create RAILS_ENV=development` (Use `production` for QA)

1. Create the default collection types:<br />`bundle exec rails hyrax:default_collection_types:create RAILS_ENV=development` (Use `production` for QA)

1. Restart the app (run this command on each of the load balanced servers):<br />`touch /srv/apps/curate_uc/tmp/restart.txt`

1. Restart Sidekiq (run this command on each of the load balanced servers):<br />`script/restart_sidekiq.sh development` (Use `production` for QA)