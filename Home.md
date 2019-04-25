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

Here's the command for moving several weeks up by one week on the calendar:

UPDATE `westbluegolf`.`week` SET `date`='2019-07-08' WHERE `id`='381';
UPDATE `westbluegolf`.`week` SET `date`='2019-07-15' WHERE `id`='382';
UPDATE `westbluegolf`.`week` SET `date`='2019-07-22' WHERE `id`='383';
UPDATE `westbluegolf`.`week` SET `date`='2019-07-29' WHERE `id`='384';
UPDATE `westbluegolf`.`week` SET `date`='2019-08-05' WHERE `id`='385';
UPDATE `westbluegolf`.`week` SET `date`='2019-08-12' WHERE `id`='386';
UPDATE `westbluegolf`.`week` SET `date`='2019-08-19' WHERE `id`='387';