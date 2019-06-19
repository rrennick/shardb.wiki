# SharDB Installation

The following instructions are for setting up SharDB. 

You can download a zip of the plugin either from this repository or at [WordPress.org](http://wordpress.org/extend/plugins/shardb/). SharDB allows those running a WordPress network (multisite) to spread the data across 16, 256 or 4096 databases plus a database for global tables. 

Initially, you will create those empty databases, then use the included migration script to copy all the tables from your original single database into new ones. The plugin includes a new database class that uses those databases.

This guide describes the process of implementing using 16 databases. 

- [Setting up the databases](https://github.com/rrennick/shardb/wiki/Setting-Up-The-Databases)
- Command line
- Installing the plugin
- Table migration

- Using 256 or 4096 databases
- Using a home database
- Backup script
- Troubleshooting
- Credits

