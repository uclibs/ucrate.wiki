1. Clone the ucrate repo<br />`git clone git@github.com:uclibs/ucrate.git`<br />`cd ucrate`

1. Run the script to update the local config files.<br />`script/copy_config_local.sh`

1. Create a new feature branch based on the **develop** branch<br />`git checkout develop`<br />`git pull`<br />`git checkout -b feature/#issuenum-branch-name`

1. Run bundler. (if bundler fails with mysql errors, comment out `gem 'mysql2'` in the Gemfile and run bundler again)<br />`bundle install`

1. Start Solr and Fedora.

1. Run the database migrations.<br />`bundle exec rake db:migrate`

1. Start the rails server.<br />`rails server`

1. Make sure the app is up and running.<br />[http://localhost:3000](http://localhost:3000)

1. Make your changes.

1. Commit your changes to local Git repository.

1. Run spec tests locally.  Make sure they all pass. <br />`bundle exec rake spec`

1. Push changes to remote feature branch. <br />`git push origin feature/#issuenum-branch-name`

1. On github.com, open a new pull request for your feature branch.

1. Make sure Travis passes. https://travis-ci.org/uclibs/ucrate

1. After someone else has merged the pull request, delete the feature branch.  **Do not merge your own pull requests.**

1. Close the resolved issue.

1. [Deploy to dev server] (Scholar@UC-App-Deployment-Procedures)

1. Create a **release** branch based on the **develop** branch.<br />`git checkout -b release`

1. Make any changes and commits needed.

1. Push the release branch to GitHub<br />`git push origin release`

1. [Deploy to QA server] https://git.uc.edu/UCLIBS/private_documentation/blob/master/Capistrano_Deploy.md

1. Complete the Change Management Form.

1. If a security scan is needed wipe content, create a scanning account, and request a scan

1. Run through the manual test script on the QA or dev server

1. Update the **CHANGELOG.md** with changes for this release

1. Merge the **release** branch into the **master** branch AND the **develop** branch.<br />`git checkout release`<br />`git pull`<br />`git checkout master`<br />`git pull`<br />`git merge release`<br />`git checkout develop`<br />`git pull`<br />`git merge release`

1. Push the master and develop branches to GitHub<br />`git checkout develop`<br />`git push origin develop`<br />`git checkout master`<br />`git push origin master`

1. In the master branch, tag a new release in Git and push it to the remote<br />`git checkout master`<br />ex. `git tag -a v1.4.0 -m '10-01-2014'`<br />`git push --tags`

1. [Deploy to production server] (Scholar@UC-App-Deployment-Procedures) (**after change request has been approved**)

1. Make any needed changes to the server environment (cron jobs, etc.)

1. Post announcement to ScholarBlog

1. Delete the local and remote **release** branches.<br />`git branch -d release`<br />`git push origin :release`

1. [Close the milestone if not already done](https://github.com/uclibs/ucrate/milestones)

1. The person that submitted the change request should provide an outcome on the change management website.
