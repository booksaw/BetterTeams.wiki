# API 
NOTE: This API is experimental, the code within it will not change, but there may be some problems when viewing javadocs etc. as full verification has not been carried out yet. 

NOTE 2: If you are confused with anything in this API, as it is known to be quite new and untested, create an issue explaining what you want to do and I will give advice. 

With this project, all changes are pushed immediately to the master branch, if you want to view the code at the time of a specific release, check the [releases page](https://github.com/booksaw/BetterTeams/releases/)

## Adding the dependency
In your plugin.yml add: `softDepend: [BetterTeams]`

Or if your plugin is reliant on betterTeams to work as expected: `depend: [BetterTeams]`

## Javadocs
To view the javadocs, view this [github html viewer](https://htmlpreview.github.io/?https://github.com/booksaw/BetterTeams/blob/master/javadocs/index.html). This will allow you to view all methods and javadocs for the whole program. The areas of the highest importance to view are [Team.java](https://htmlpreview.github.io/?https://github.com/booksaw/BetterTeams/blob/master/javadocs/com/booksaw/betterTeams/Team.html), this class is the class which handles all management for an individual team.

## Basic Methods
As teams are the fundamental system which this plugin is based off. Most of the time the first thing you will need to do is get the Team that you need, this can be done using several values:
* With a player who is in a team: `Team.getTeam(Player player)` This static method will return the team that the player is in, or null if they are not in a team. 
* With a team name: `Team.getTeam(String teamName)` This static method will return the team that has that name. like Minecraft player names, this should only be used when allowing a player to run a command, this is because team names can be changed.
* With the team UUID: `Team.getTeam(UUID teamUUID)` This is the recommended method when storing a reference to a team, this is because it will remain constant for the entire existence of a team.  
Once you have a team view the [Team class](https://htmlpreview.github.io/?https://github.com/booksaw/BetterTeams/blob/master/javadocs/com/booksaw/betterTeams/Team.html) to see what methods are available. 

[TeamPlayers:](https://htmlpreview.github.io/?https://raw.githubusercontent.com/booksaw/BetterTeams/master/javadocs/com/booksaw/betterTeams/TeamPlayer.html) are players which are in a team, In short this class is used as a wrapper to store all information about a player relating to their status with their current team (ie rank). these should only be used to get values and change their ranks, read the javadocs carefully as some methods should not be used. 
## Events 
The plugin contains a few events which are supported within the Spigot event system, this means that you just need to register the event like any other spigot event. The events for this plugin are:
* [BelowNameChangeEvent](https://github.com/booksaw/BetterTeams/blob/master/javadocs/com/booksaw/betterTeams/customEvents/BelowNameChangeEvent.html) - This is called whenever the team name displayed next to the player's nametag is changed. 
* [PrePurgeEvent](https://htmlpreview.github.io/?https://github.com/booksaw/BetterTeams/blob/master/javadocs/com/booksaw/betterTeams/customEvents/PrePurgeEvent.html) - This is called before a purge happens and can be useed to carry out any processing required before one.

