**Note:** Deleting a user can have unintended consequences when there are proxies, groups, and other things tied to that user.

1. Start the rails console:<br />`bundle exec rails console production` or `bundle exec rails console production`

1. Delete the user's record:<br />Example: `User.where(email: 'user@example.com').first.delete`
