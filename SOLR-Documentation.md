Things we have to do to verify Solr 8 is ready for production.
1. Copy Production content (Fedora and SOLR) to QA.
1. Confirm Files attach to work and collection membership remains intact.
1. Update the HEAP Memory in the log4j.xml file in /etc
1. Review other configurations in Logging and log4j.xml
1. Test Reindex v Samvera Reindex
1. Time a FULL Reindex to determine how long it should take for our collection.
1. just remove -XX:+UseLargePages JVM


# Anaylze SOLR

## SOLR Cores and Schema.xml and SolrConfg.xml

## SolrConfg.xml

The solrconfig.xml file is the configuration file with the most parameters affecting Solr itself.

While configuring Solr, you’ll work with solrconfig.xml often, either directly or via the [Config API](https://solr.apache.org/guide/8_8/config-api.html#config-api) to create "configuration overlays" (configoverlay.json) to override the values in solrconfig.xml.

In solrconfig.xml, you configure important features such as:

request handlers, which process the requests to Solr, such as requests to add documents to the index or requests to return results for a query

listeners, processes that "listen" for particular query-related events; listeners can be used to trigger the execution of special code, such as invoking some common queries to warm-up caches

the Request Dispatcher for managing HTTP communications

the Admin Web interface

parameters related to replication and duplication (these parameters are covered in detail in [Legacy Scaling and Distribution](https://solr.apache.org/guide/8_8/legacy-scaling-and-distribution.html#legacy-scaling-and-distribution))

The solrconfig.xml file is located in the conf/ directory for each collection. Several well-commented example files can be found in the server/solr/configsets/ directories demonstrating best practices for many different types of installations.
/var/solr

## SOLR Binaries and server configuration
/opt/solr

## GUI : /admin/info/
Logger
Core Admin
Query

## Blacklight Integration

## Steps to Update
Set a FREEZE on Scholar content. 

         	1. * Deploy cap deploy prod

1. * 	•	Login into Web Server

1. * 	Change Login Route /login /error (both web servers)
1. * 	•	
1. * 	•	Run rake hyrax:count RAILS_ENV=Production to get a count of all works in each work type.
1. * 	•	
1. * 	•	Run rake scholar:pidsout RAILS_ENV=Production

1. * 	•	
1. * 	•	Login into Solr Server  
1. * 	•	As the root user, stop solr with service solr stop 
1. * 	•	Back up /var/solr to ... tar -cvf solr.tar solr

1. * 	CD /opt
1. * 	•	
1. * 	•	Delete the existing /opt/solr symlink... rm solr 
1. * 	•	Download solr-8.11.1.tgz from https://solr.apache.org/downloads.html 
1. * 	•	Uncompress solr-8.11.1.tgz to /opt/solr-8.11.1 
1. * 	•	Create a new symlink for /opt/solr-8.11.1 to /opt/solr.... ln -s solr-8.11.1 solr
1. * 	•	
1. * 	•service so
1. * 	•	As the root user, start solo with service solr start
1. * 	•	
1. * 	•	Delete everything from SOLR using the CURL command

1. * 	•	curl http://localhost:8983/solr/collection1/update?commit=true -H "Content-Type: text/xml" --data-binary '<delete><query>*:*</query></delete>' 
1. * 	•	Login into Web Server 
1. * 	•	bundle exec rails console production on web server 
1. * 	•	Run solr reindex (ActiveFedora::Base.reindex_everything)
1. * 	•	
1. * 	If reindex doesn’t run than you need to create a new core on solr with the existing name pointing to the correct xml files
1. * 	•	
1. * 	•	If there is anything wrong with the results, then run rake scholar:resave
1. * 	•	
1. * 	Run rake hyrax:count to get a count of all works in each work type and compare results.

1. * 	•	Confirm upgrade was successful and release the FREEZE.



## Steps to Maintain


## Steps to Configure

update, maintain, and configure
