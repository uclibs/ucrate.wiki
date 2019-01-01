First, create an admin account (adapted from [here](https://github.com/uclibs/scholar_uc/wiki/Administrative-User)):

### Add an initial admin user via command-line

Run rails console

```ruby
$ rails c
```

### Add the administrative role to an administrative user:

```ruby
admin = Role.find_or_create_by(name: "admin")
admin.users << User.find_by_user_key( "your_admin_users_email@fake.email.org" )
admin.save
```
### Add more admin users
You can add more administrative users via the command-line like you did above, or you can do so via the UI:

* Login as an admin user
* Browse to [http://localhost:3000/roles](http://localhost:3000/roles)
* Select a role and add one or more users to it

### Confirm user was made an admin
Run the following commands in the rails console:

```ruby
u = User.find_by_user_key( "your_admin_users_email@fake.email.org" )
u.admin?
# => true
```

[Source](https://github.com/projecthydra/sufia/wiki/Making-Admin-Users-in-Sufia)

### Load workflows and admin sets

1. Load the workflows: `./bin/rails hyrax:workflow:load`
1. Create a default admin set: `./bin/rails hyrax:default_admin_set:create`
1. To test, login as your user and go to http://localhost:3000/dashboard/my/works?locale=en - you should see the `Add new work` button.
