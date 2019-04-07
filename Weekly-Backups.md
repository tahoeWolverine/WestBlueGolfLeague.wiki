After every batch of scores comes in (and following internal db changes like start of year, rainout change, playoffs, etc) the data needs to be backed up. We do this by backing up the production data into git itself in our scripts folder.

To do so open MySQL Workbench and connect to the production site db. From the navigator menu, select "Data Export". Select westbluegolf checkbox and then select the "Export to Self-Contained File" option with the "Create Dump in a Single Transaction" checkbox. It seems generally needed to check the box for "Include Create Schema" as well; I think this only applies for when new devs would run localPopulate the first time. Don't worry too much about the name; once created, the file should be renamed according to the date format already present.

Once you have the backup, commit along with a change to localPopulate.bat with the filename of the latest backup.

If there is a db issue, you can use the Data Import/Restore option to get the previous data back up and running. It's good to time this during the middle of the week so there is no effect on the score entry that may be taking place on Tuesday and Wednesday.