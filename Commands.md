These are the commands that can be run by players/console.  
Each command has their respective permissions (written in italics) linked to them.

All commands start with `/dailyrewards`  
Aliases: `daily`, `loftydaily`, `loftydailyrewards`  
Arguments enclosed in `[]` are optional.  
Arguments enclosed in `{}` are required.

## Player Commands
**/dailyrewards [open]**  
&ensp;_dailyrewards.open_  
&ensp;Open the DailyRewards menu. Player-only command.

**/dailyrewards help**  
&ensp;Shows a list of commands that the player can use.

## Admin Commands

**/dailyrewards reload**  
&ensp;_dailyrewards.reload_  
&ensp;Reload the configuration files.  

**/dailyrewards skip {player}**  
&ensp;_dailyrewards.skip_  
&ensp;Skips the player's waiting time for the next claim.

**/dailyrewards set streak {player} {amount}**  
&ensp;_dailyrewards.set_  
&ensp;Change the player's CURRENT streak to the specified amount.

**/dailyrewards set higheststreak {player} {amount}**  
&ensp;_dailyrewards.set_  
&ensp;Change the player's HIGHEST streak to the specified amount.

**/dailyrewards migrate [player]**  
&ensp;_dailyrewards.migrate_  
&ensp;Migrates from SQLite to MySQL and vice versa.  
&ensp;If player is indicated, migrate only that players data and OVERRIDE.  
&ensp;If player is not indicated, migrate everyone's data WITHOUT OVERRIDING CURRENT DATA.      

