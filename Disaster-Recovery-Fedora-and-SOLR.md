# This document shows what to do to transfer PROD content to QA 
## Fedora
1. Request transfer of content from UCIT : xxxx.xx.xx.xx:/ifs/data/hydramata/hydra-p1/fcrepo/ directory in the xxxx.xx.xx.xxx:/ifs/uclfs1/hydra-q1/fcrepo-prod/ directory.
1. sudo su - tomcat
1. /opt/tomcat/bin/shutdown.sh
1. sudo systemctl stop mysqld
1. sudo mv /mnt/hydra/fcrepo to /mnt/hydra/fcrepo_qa
1. sudo mv /mnt/hydra/fcrepo_prod to /mnt/hydra/fcrepo
1. chown -R tomcat backup
1. chown -R tomcat data
1. chown -R mysql mysql
1. sudo chmod -R u+w data
1. sudo systemctl start mysqld
1. sudo -I
1. runuser -l tomcat -c '/mnt/hydra/fcrepo/etc/fcrepo_start.sh'

## SOLR

1. Transfer content from SOLR QA /var/solr to PROD /var/solr_prod
1. Sudo -I
1. Service solr stop
1. mv solr solr_qa
1. Tar -xvf solr_prod.tar solr
1. Service solr start
1. /script/restartsidekiq.sh production

## Users

1. Recreate each user by e-mail.  
1. Create rake task to loop through file of emails.

## Database
