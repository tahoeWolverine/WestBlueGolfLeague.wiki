localpopulate

One of the main development tips is using scripts/localpopulate.bat to keep your database fresh. It will prompt you for your MySql credentials for the local database (username - root, password - mysql-pwd), and then attempt to load the backup specified inside the script. It's extremely easy to alter the backup to be loaded.