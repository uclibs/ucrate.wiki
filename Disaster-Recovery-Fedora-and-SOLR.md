Fedora Content Transfer
sudo su - tomcat
/opt/tomcat/bin/shutdown.sh
sudo systemctl stop mysqld
sudo mv /mnt/hydra/fcrepo to /mnt/hydra/fcrepo_qa
sudo mv /mnt/hydra/fcrepo_prod to /mnt/hydra/fcrepo
chown -R tomcat backup
chown -R tomcat data
chown -R mysql mysql

sudo chmod -R u+w data

sudo systemctl start mysqld
sudo -I
runuser -l tomcat -c '/mnt/hydra/fcrepo/etc/fcrepo_start.sh'