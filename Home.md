Welcome to the WestBlueGolfLeague wiki!

Here are some helpful pages:

https://github.com/tahoeWolverine/WestBlueGolfLeague/wiki/Development-Tips

https://github.com/tahoeWolverine/WestBlueGolfLeague/wiki/Creating-a-season

https://github.com/tahoeWolverine/WestBlueGolfLeague/wiki/Weekly-Backups

https://github.com/tahoeWolverine/WestBlueGolfLeague/wiki/Handling-Rainouts

https://github.com/tahoeWolverine/WestBlueGolfLeague/wiki/Handling-Playoffs

Additional:

General editing of the production db is pretty easy; editing in MySql Workbench and then applying also gives you the SQL to allow for more understanding and modification. Here's some that came out as part of changing the courses for several weeks:

UPDATE `westbluegolf`.`week` SET `courseId`='25' WHERE `id`='365';
UPDATE `westbluegolf`.`week` SET `courseId`='26' WHERE `id`='366';
UPDATE `westbluegolf`.`week` SET `courseId`='27' WHERE `id`='367';
UPDATE `westbluegolf`.`week` SET `courseId`='24' WHERE `id`='368';
UPDATE `westbluegolf`.`week` SET `courseId`='25' WHERE `id`='369';
UPDATE `westbluegolf`.`week` SET `courseId`='26' WHERE `id`='370';