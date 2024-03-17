# Initial Login
## Admin Users
The Admin field in the **members** table determines the capabilities of a user:
- 0 is for general users who cannot perform any admin except to edit their own details..
- 1 is for users who can access the admin pages to add suggested books, edit member details, edit the calendar. They cannot edit users' admin status.
- 2 is for an admin super-user who can edit the admin status of other users.
## First Login
A single super-admin user is set up in the initial database with credentials as follows:
- Login: admin
- Password: github_Default1

Once logged in with these credentials you can start adding members, books and calendar dates. I suggest you change the Admin user details to be your own and change the password to something strong.