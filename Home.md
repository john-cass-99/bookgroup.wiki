# Setting up 'bookgroup' After Downloading Code
## Set up MySql Database
1. Create a database with utf8 as the default character set. You can call it anything you like; here I will use bgdb as an example name.<br/>
`CREATE DATABASE bgdb DEFAULT CHARSET utf8;`<br/>
`USE bgdb;`
2. Now use the bookgroup.sql file in the Docs folder in the repo to create the database elements:<br/>
`SOURCE (path to repo)/Docs/bookgroup.sql`<br/>
(NB. *The SOURCE command requires forward slash separators and NO terminating semicolon*).
3. Create a database user (or use an existing user).
4. Give them full access to bgdb.*<br/>
`GRANT ALL ON bgdb.* TO 'user'@'host';`<br/>
`FLUSH PRIVILEGES;`
## Connect 'bookgroup' Code to Database
*I use a file called **inf1.php** for settings for several projects and another called **variables.php** for settings specific to the current project.*
1. Create a file in the folder ABOVE the bookgroup folder called **inf1.php**.
2. Add the following content:<br/>
`$dbuser = 'user;`<br/>
`$dbpwd  = 'password';`<br/>
`$bookgroup_db = 'bgdb';`<br/>
`$host = 'localhost';`<br/>
`$showPDOErrors = false;`<br/>
Modify the contents as appropriate for your installation.
3. Edit the file **variables.php** in the repo. Set the name for your bookgroup in variable $bookgroup_name.