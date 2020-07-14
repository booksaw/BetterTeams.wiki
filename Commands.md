# Commands
## /team
For permissions view the [permissions page](https://github.com/booksaw/BetterTeams/wiki/Permissions)

All /team commands can have a cost and cooldown associated with them, to edit these details, view the team.yml file within the plugin folder. 

* /team join <team> - Joins the specified team
* /team create <team> - Creates a new team with that name
* /team leave - Leaves the current team
* /team home - Teleports to the teams home location
* /team chat [message] - If a message is included, it will send a single message to the team chat, if no message is included the player will be moved to the team chat (all further messages will go there)
* /team info [team/player] - Provides information on the team or the team that the specified player is in.
* /team top - View the top teams
* /team rank [team] - View the rank of a team
* /team bal - View your teams balance
* /team deposit <amount> - Deposit money into the teams balance

* /team 
* /team help - Provides a personalised help page, which will only show the commands that the user has access to

Commands that admins and owners of teams have access to:
* /team invite <player> - Invites the specified player to the team
* /team kick <player> - Kicks the specified player from the team (players can only kick members a lower rank than their own)
* /team ban <player> - Bans a player from the team (players can only ban users a lower rank than their own)
* /team unban <player> - Allows the specified player to join back into the team.
* /team sethome - Sets the location of the team home (accessed by /team home)
* /team delhome - Delete your teams home
* /team withdraw <amount> - Withdraw money from the teams balance

Commands that only the owners of teams have access to:
* /team disband - Forces all members of the team to leave (cannot be undone)
* /team name <name> - Changes the name of the team
* /team description <description> - Changes the description of the team
* /team open - Toggles if the team is invite-only or open to everyone
* /team promote <player> - Promotes a player to the next rank
* /team demote <player> - Demotes a player from their current rank
* /team title <player/me> <title> - Change that players title within the team
* /team color <color> - Change the color of the team name


## /teama 
For permissions view the [permissions page](https://github.com/booksaw/BetterTeams/wiki/Permissions)

Admin commands can have the prefix [teamadmin] or [teama] both work exactly the same
* /teama help - Displays a help page of all admin commands
* /teama reload - Reloads all configuration files
* /teama chatspy - Spy on messages sent to team chats
* /teama title < player > <title> - Sets that players title
* /teama home <team> - Teleport to a teams home
* /teama version - View better teams plugin version
* /teama holo create - Creates a hologram at your location (requires [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays))
* /teama holo delete - Deletes the closest hologram to you (requires [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays))