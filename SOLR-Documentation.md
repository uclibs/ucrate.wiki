# SOLR 8 Guide : 
https://solr.apache.org/guide/8_11/about-this-guide.html

# SOLR 8 Configuration : /var/solr

## solr.xml

[https://solr.apache.org/guide/8_11/format-of-solr-xml.html](https://solr.apache.org/guide/8_11/format-of-solr-xml.html)

## core.properties

[https://solr.apache.org/guide/8_11/defining-core-properties.html](https://solr.apache.org/guide/8_11/defining-core-properties.html)

## log4j.properties :

[https://solr.apache.org/guide/8_11/configuring-logging.html](https://solr.apache.org/guide/8_11/configuring-logging.html)

## solrconfg.xml : 

[https://solr.apache.org/guide/8_11/configuring-solrconfig-xml.html](https://solr.apache.org/guide/8_11/configuring-solrconfig-xml.html)

## schema.xml : 

[https://solr.apache.org/guide/8_11/overview-of-documents-fields-and-schema-design.html](https://solr.apache.org/guide/8_11/overview-of-documents-fields-and-schema-design.html)

# Admin Web interface

[https://solr.apache.org/guide/8_11/overview-of-the-solr-admin-ui.html](https://solr.apache.org/guide/8_11/overview-of-the-solr-admin-ui.html)

# Blacklight Integration

[https://github.com/projectblacklight/blacklight/wiki/Indexing-your-data-into-solr](https://github.com/projectblacklight/blacklight/wiki/Indexing-your-data-into-solr)

```
class MyModel < ActiveRecord::Base
      after_save :index_record
      before_destroy :remove_from_index

      attr_accessible :field_i_want_to_index

      def to_solr
        # *_texts here is a dynamic field type specified in solrconfig.xml
        {'id' => id,
         'field_i_want_to_index_texts' => field_i_want_to_index}
      end

      def index_record
        SolrService.add(self.to_solr)
        SolrService.commit
      end

      def remove_from_index
        SolrService.delete_by_id(self.id)
        SolrService.commit
      end
    end

```
## Dynamic Fields

[https://solr.apache.org/guide/8_11/dynamic-fields.html](https://solr.apache.org/guide/8_11/dynamic-fields.html)

## Catalog Controller

[https://github.com/projectblacklight/blacklight/wiki/Configuration---Solr-fields](https://github.com/projectblacklight/blacklight/wiki/Configuration---Solr-fields)

## Search Builder

[https://samvera.github.io/building-searches.html](https://samvera.github.io/building-searches.html)

## Steps to Update

1. Set a FREEZE on Scholar content. 
1. Deploy cap deploy prod
1. Login into Web Server
1. Change Login Route /login /error (both web servers)
1. Run rake hyrax:count RAILS_ENV=Production to get a count of all works in each work type.	
1. Run rake scholar:pidsout RAILS_ENV=Production
1. Login into Solr Server  
1. As the root user, stop solr with service solr stop 
1. Back up /var/solr to ... tar -cvf solr.tar solr
1. CD /opt	
1. Delete the existing /opt/solr symlink... rm solr 
1. Download solr-8.11.1.tgz from https://solr.apache.org/downloads.html 
1. Uncompress solr-8.11.1.tgz to /opt/solr-8.11.1 
1. Create a new symlink for /opt/solr-8.11.1 to /opt/solr.... ln -s solr-8.11.1 solr
1. As the root user, start solo with service solr start
1. Delete everything from SOLR using the CURL command
1. curl http://localhost:8983/solr/collection1/update?commit=true -H "Content-Type: text/xml" --data-binary '<delete><query>*:*</query></delete>' 
1. Login into Web Server 
1. bundle exec rails console production on web server 
1. Run solr reindex (ActiveFedora::Base.reindex_everything)	
1. If reindex doesn’t run than you need to create a new core on solr with the existing name pointing to the correct xml files
1. If there is anything wrong with the results, then run rake scholar:resave
1. Run rake hyrax:count to get a count of all works in each work type and compare results.
1. Confirm upgrade was successful and release the FREEZE.

## Steps to ReIndex

1. Connect to DTS Jump Server.
1. Use tmux to connect to web server.
1. bundle exec rails console production
1. ActiveFedora::Base.reindex_everything
1. ActiveFedora::Indexing.reindex_everything is overridden to actually call Samvera::NestingIndexer.reindex_all!
[https://samvera.github.io/nested-indexing.html](https://samvera.github.io/nested-indexing.html)
1. Samvera::NestingIndexer.reindex_all!(extent: Hyrax::Adapters::NestingIndexAdapter::FULL_REINDEX)


## Steps to Configure

 * On the mysql server : /etc/my.cnf.d/mariadb-server.cnf and under the [mysqld] section add max_allowed_packet=128M restart mysqld service
*  On the mysql server : /etc/my.cnf.d/mariadb-server.cnf and under the [mysqld] section add wait_timeout=XXXX restart mysqld service

*  On the SOLR server : Add more RAM from 6 GB to 12 GB
*  On the SOLR server : Increase the HEAP size from 4GB to 10GB.
*  Update the HEAP Memory in the in /etc/default/solr.in.sh
*  SOLR_JAVA_MEM="-Xms4000m -Xmx4000m"
*  SOLR_JAVA_MEM="-Xms10000m -Xmx10000m"
*  RECOMMEND 8000m - 16000m
*  [https://solr.apache.org/guide/8_11/jvm-settings.html](https://solr.apache.org/guide/8_11/jvm-settings.html)

*  On the SOLR server : /etc/default/solr.in.sh
*  open file limit to 65000
*  max processes limit to 65000
*  GC_TUNE="-XX:-UseLargePages" JVM /etc/default/solr.in.sh

## Tutorials

* [https://www.nopio.com/blog/create-search-application-blacklight/](https://www.nopio.com/blog/create-search-application-blacklight/)
* [https://solr.apache.org/guide/solr/latest/getting-started/solr-tutorial.html](https://solr.apache.org/guide/solr/latest/getting-started/solr-tutorial.html)
* [https://www.solrtutorial.com/solr-in-5-minutes.html](https://www.solrtutorial.com/solr-in-5-minutes.html)
