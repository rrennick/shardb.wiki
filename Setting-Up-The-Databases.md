Before we run the migration script or the plugin code, we need to create all the databases to house the data.

### Web Host Control Panel

Log into your web host control panel, and look for a database related icon. In cPanel, this has a MySQL logo and is called `MySQL Databases`.

1. Create 16 databases  (See example screenshot below), named `0`-`9`, `a`-`f` and `global`. You are free to call the databases anything you like, the screenshot is just an example for ease of use. The global table must be named `global`. 

* * If you are using cPanel each database is prefixed with your web host user account name.
* * For other server configurations, ensure the database names all have the same prefix.
* * In either case, it is important that the `a`-`f` and `global` be lowercase letters. *MySQL database names are case sensitive.*

2. Add the same database user to all databases we just created, with ALL privileges. (In cPanel, this is in the same menu screen.)

