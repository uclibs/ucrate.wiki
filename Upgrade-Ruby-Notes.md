Steps for installing Ruby without RVM or RBENV
1. download the ruby .tar.gz from https://www.ruby-lang.org/en/downloads/ 
1. uncompress the tarball 
1. cd into the uncompressed directory 
1. ./configure --prefix=/usr/local
1. make 
1. sudo make install 
1. test the proper version is in place with ruby -v

If bundler give you a problem, manually install
gem install bundler:1.17.3 --user-install

To make sure that there are no old versions of ruby installed wipe
* /srv/apps/.gem
* /srv/apps/.bundle 
* /srv/apps/.cache
* /srv/apps/scholar_capistrano/shared/vendor/bundle/ruby/2.*