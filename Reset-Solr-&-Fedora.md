Do the following steps in order (In the ucrate root directory):

1. Clean Solr <br/>
`solr_wrapper -d solr/config/ --collection_name hydra-development clean`<br/>
`solr_wrapper -d solr/config/ --collection_name hydra-test clean`
1. Start Solr <br/>
`solr_wrapper -d solr/config/ --collection_name hydra-development`
1. Remove the fedora directory <br/>
`rm -r tmp/fcrepo4-development-data/`
1. Start Fedora <br/>
`fcrepo_wrapper -p 8984`
1. Note: You may need to run the following commands in the rails console (`rails console`) <br/>
`AdminSet.find('admin_set/default').delete`<br/>
`ActiveFedora::Base.eradicate('admin_set/default')`
1. Create the default Admin Set (may need to run twice) <br/>
`bin/rails hyrax:default_admin_set:create`
1. Create default collection types <br/>
`bundle exec rails hyrax:default_collection_types:create`