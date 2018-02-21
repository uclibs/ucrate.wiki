First, create an admin account (adapted from [here](https://github.com/samvera/hyrax/wiki/Setting-up-test-app-for-workflow)):

1. Run the server and register `admin@example.com` (designated at `config/role_map.yml`) from a browser window.
1. Close your rails server
1. Load the workflows: `rails hyrax:workflow:load`
1. Create a default admin set: bin/rails hyrax:default_admin_set:create
1. To test, login as your user and go to http://localhost:3000/dashboard/my/works?locale=en - you should see the `Add new work` button.
