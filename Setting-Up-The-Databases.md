*Before we run the migration script or the plugin code, we need to create all the databases to house the data.*

### Web Host Control Panel

Log into your web host control panel, and look for a database related icon. In cPanel, this has a MySQL logo and is called `MySQL Databases`.

1. Create 16 databases  (See example screenshot below), named `0`-`9`, `a`-`f` and `global`. You are free to call the databases anything you like, the screenshot is just an example for ease of use. The global table must be named `global`. 

 * If you are using cPanel each database is prefixed with your web host user account name.
 * For other server configurations, ensure the database names all have the same prefix.
 * In either case, it is important that the `a`-`f` and `global` be lowercase letters. **MySQL database names are case sensitive.**

2. Add the same database user to all databases we just created, with ALL privileges. (In cPanel, this is in the same menu screen.)

### Command Line

If you have SSH access, you can also create the databases via the terminal by using the following commands:
- Replace `your_prefix_` with your database prefix
- Replace `your_user` with your database user

```
$ for D in 0 1 2 3 4 5 6 7 8 9 a b c d e f global; do \
echo CREATE DATABASE your_prefix_$D';' >> db-create.sql; \
echo GRANT ALL ON your_prefix_$D.* TO your_user';' >> db-create.sql; \
done
```

Check that the file contains the correct SQL statements with

```
$ cat db-create.sql
CREATE DATABASE your_prefix_0; 
GRANT ALL ON your_prefix_0.* TO your_user; 
CREATE DATABASE your_prefix_1; 
GRANT ALL ON your_prefix_1.* TO your_user; 
CREATE DATABASE your_prefix_2; 
GRANT ALL ON your_prefix_2.* TO your_user; 
CREATE DATABASE your_prefix_3; 
GRANT ALL ON your_prefix_3.* TO your_user; 
CREATE DATABASE your_prefix_4;
GRANT ALL ON your_prefix_4.* TO your_user; 
CREATE DATABASE your_prefix_5; 
GRANT ALL ON your_prefix_5.* TO your_user; 
CREATE DATABASE your_prefix_6; 
GRANT ALL ON your_prefix_6.* TO your_user; 
CREATE DATABASE your_prefix_7; 
GRANT ALL ON your_prefix_7.* TO your_user; 
CREATE DATABASE your_prefix_8; 
GRANT ALL ON your_prefix_8.* TO your_user; 
CREATE DATABASE your_prefix_9; 
GRANT ALL ON your_prefix_9.* TO your_user; 
CREATE DATABASE your_prefix_a; 
GRANT ALL ON your_prefix_a.* TO your_user; 
CREATE DATABASE your_prefix_b; 
GRANT ALL ON your_prefix_b.* TO your_user; 
CREATE DATABASE your_prefix_c; 
GRANT ALL ON your_prefix_c.* TO your_user; 
CREATE DATABASE your_prefix_d; 
GRANT ALL ON your_prefix_d.* TO your_user; 
CREATE DATABASE your_prefix_e; 
GRANT ALL ON your_prefix_e.* TO your_user; 
CREATE DATABASE your_prefix_f; 
GRANT ALL ON your_prefix_f.* TO your_user; 
CREATE DATABASE your_prefix_global; 
GRANT ALL ON your_prefix_global.* TO your_user;
```

If you made an error, delete `db-create.sql`, correct the script above and re-run it.

Once you have the correct SQL statements, you can execute those with

`$ mysql -u admin_user -padmin_pass < db-create.sql`

Verify that the databases were created correctly with

```
$ mysql -u admin_user -padmin_pass
mysql>show databases;
...
mysql>exit
``` 