### About Command

TextWar's command system is divided into Command and Action. Action is the player's operation command, which is generally a simple action without parameters. Command is a complex operation command, which can be passed in parameters, and the name is generally used as the first one. Characters, such as `/help`

### Command Permission

The authority of the command is specified here

- all `Everyone can use`
- admin `Normal players cannot use`
- player `Administrators can not use, ordinary players can use`
- console `Only the console can be used`

### Server Command

1. CloseCommand

name `/close`

description `close the server`

permission `admin`

2. ExitCommand

name `/exit`

description `exit the game`

permission `all`

ps `if you disconnect the server,you will exit too.`

3. HelpCommand

name `/help`

description `list all of the commands`

permission `all`

4. ReloadCommand

name `/reload`

description `reload the server`

permission `admin`

5. SetAdminCommand

name `/admin name true/false`

description `add a player as a admin`

permission `admin`

### Server Action
1. wsad

description `player moving: w is up,s is down,a is left,d is right`
