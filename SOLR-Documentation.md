Things we have to do to verify Solr 8 is ready for production.
1. Copy Production content (Fedora and SOLR) to QA.
1. Confirm Files attach to work and collection membership remains intact.
1. Update the HEAP Memory in the log4j.xml file in /etc
1. Review other configurations in Logging and log4j.xml
1. Test Reindex v Samvera Reindex
1. Time a FULL Reindex to determine how long it should take for our collection.


# Anaylze SOLR

## SOLR Cores and Schema.xml and SolrConfg.xml
/var/solr

## SOLR Binaries and server configuration
/opt/solr

## GUI : /admin/info/
Logger
Core Admin
Query

## Blacklight Integration
