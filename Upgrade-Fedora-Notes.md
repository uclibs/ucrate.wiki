1. 	Login to JUMP Server : ssh sshap1prd01l.ad.uc.edu
1. 	Login to SOLR Server : ssh libschpsl1.private
1. 	Stop SOLR : sudo service solr stop
1. 	Logout of SOLR Server : exit
1. 	Login to Fedora Server : ssh libschpfl1.private
1. 	Sudo -s
1. 	Stop Tomcat : /opt/tomcat/bin/shutdown.sh
1. 	Navigate to /opt/tomcat/webapps
1. 	Rename fedora.war fedora.old
1. 	wget https://github.com/fcrepo/fcrepo/releases/download/fcrepo-4.7.6/fcrepo-webapp-4.7.6.war
1. 	mv fcrepo-webapp-4.7.6.war fedora.war
1. 	/mnt/hydra/fcrepo/etc/fcrepo_start.sh
1. 	Logout of Fedora Server : exit
1. 	Login to SOLR Server : ssh libschpsl1.private
1. 	Start SOLR Server : sudo service solr start
1. 	Exit SOLR Server : exit
1. 	Login into both WEB SERVERS (ssh libschpwl1.private and ssh libschpwl2.private)
1. 	sudo su – scholar
1. 	cd curate_uc
1. 	Touch Application on web Server  : touch tmp/restart.txt
1. 	Restart SideKIQ application : ./scripts/restart_sidekiq.sh production
1. 	You don’t need to do this on the 2nd Web Server
1. 	Test scholar.uc.edu and Double Tunnel to Fedora Web Interface