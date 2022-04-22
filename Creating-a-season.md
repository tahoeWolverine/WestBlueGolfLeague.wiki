Around March/April of every year, we need to prep the site for the upcoming season. There is a captain's meeting each year where the commissioner (Pete) or a proxy will attend and receive the Mondays which are blocked off for the league, along with course assignments. From that, we can start to formulate the 14 regular season Mondays and 2 post-season rounds, along with their courses.

The first task is to make sure the site is configured to recognize the latest year. At this point, that's just a hard-coded variable in GolfYear.cs; update that to the latest year and redeploy the site.

The second task to to practice "Create new year" with the info we're formulating. You select the 14 Mondays (the 2 post-season rounds are added manually later in the season), then the teams playing, then paste in a list of the players (1 player per line, in groups delimited by an extra newline, each starting with the team name). Do this locally and make sure that things end up looking good. Feel free to enter some scores for week 1 to test it.

Make sure to double check that the matchups are generated properly; for a 7 team league, each team should play each other team twice, and those matchups should be at inverse time-slots from each other (to keep timing balanced for all teams).

Watch out for holiday Mondays the course gives us off; they may skip weeks in the course cycle and there's nothing we can do about it. Occasionally, the league will choose to take additional Mondays off; same deal with the course cycle. Courses are automatically cycled during the the initial creation process. If there is a discrepancy, courses need to be changed in the data manually.

Database fixes can be handled 2 ways: connecting to the live database, or fixing locally, backing up, and then restoring the production site to the backup. I prefer just fixing it live after local practice, obviously after doing a backup of live.

Once the year is created, the only other task before the season starts is to add new players. This is done via the add new player tool. Players can either be new or returning; generally we use returning even for players that have been out of the league for a few years to pull forward the handicap. If for some reason a returning player is awarded a fresh handicap, just use new player; name is not a unique field for players.

Additionally, there may be changes to the rules and instructions page required by Pete and/or the Captains. There may also be changes to the handicap system or other things; try and stay on top of these.

In 2022, we ran into a situation where week 1 needed to have a specific set of matchups. The following assisted in properly altering the teams (teammatchuptoteam data). Delete the team not playing in the week, add the team that is, and then query to confirm. This is done either once or twice per matchup depending on if either of the teams is intended to remain.

DELETE FROM westbluegolf.teammatchuptoteam WHERE teamMatchupId = 1577 AND teamId = 4;
INSERT INTO westbluegolf.teammatchuptoteam (teamMatchupId, teamId) VALUES ('1577', '30');

SELECT * FROM westbluegolf.teammatchuptoteam WHERE teamMatchupId > 1570;