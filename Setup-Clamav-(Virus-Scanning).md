Note: This is only necessary if you need virus scanning, and remember to uncomment the clamav gem before commiting

1. Make sure that you have Clamav installed `brew install clamav`
1. Go into the repository and uncomment the clamav gem in the Gemfile `gem 'clamav'`
1. Duplicate and rename the freshclam.conf.sample file `cp /usr/local/etc/clamav/freshclam.conf.sample /usr/local/etc/clamav/freshclam.conf`
1. Edit freshclam.conf and comment out the line that starts with Example `vim freshclam.conf`
1. Save the file
1. Update your local virus definitions `freshclam`