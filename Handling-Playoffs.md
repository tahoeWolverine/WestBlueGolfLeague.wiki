Playoffs are coded to compute their own "prediction" matches prior to the field being set, so all that is need initially is for two new weeks to be added and designate as playoff.

`INSERT INTO `westbluegolf`.`week` (`id`, `date`, `courseId`, `yearId`, `isBadData`, `seasonIndex`, `isPlayoff`, `pairingId`) VALUES ('371', '2018-08-20', '27', '21', '0', '15', '1', '3');

INSERT INTO `westbluegolf`.`week` (`id`, `date`, `courseId`, `yearId`, `isBadData`, `seasonIndex`, `isPlayoff`, `pairingId`) VALUES ('372', '2018-08-27', '24', '21', '0', '16', '1', '1');`


Once the playoffs are set (via final week 14 points), the teamMatchups must be entered manually (matches themselves will be generated from score entry). TeamMatchups need "consolation" "thirdplace" or "championship" in playoffType field, and matchOrder 0,1,2 to correlate to tee times. Currently, consolation goes first so is 0, and so on.

`INSERT INTO `westbluegolf`.`teammatchup` (`id`, `playoffType`, `weekId`, `matchComplete`, `matchOrder`) VALUES ('1764', 'consolation', '484', '0', '0');
INSERT INTO `westbluegolf`.`teammatchup` (`id`, `playoffType`, `weekId`, `matchComplete`, `matchOrder`) VALUES ('1765', 'thirdplace', '484', '0', '1');
INSERT INTO `westbluegolf`.`teammatchup` (`id`, `playoffType`, `weekId`, `matchComplete`, `matchOrder`) VALUES ('1766', 'championship', '484', '0', '2');`


teamMatchuptoteam data also needs to be entered, and this requires each team's primary id from the db. This can be found on the website url for each team page in format /Team/{teamId}. Each teammatchup id (entered previously) will have 2 records in this table, one for each teamId.

Example of teamMatchupToTeam:

`INSERT INTO westbluegolf.teammatchuptoteam (teamMatchupId, teamId) VALUES ('1622', '30');`

After week 1 playoff results come in, the week 2 predictions will begin to fill out; once all results are in, another manual entry of teamMatchups will need to be made.

Remember to backup the data before and after such operations.