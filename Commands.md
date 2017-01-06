Here there is a list with all the commands, aliases and usages of the commands. It also contains some examples and an explanation of what each command does.

Command | Aliases | Example | What it does
------------ | ------------- | ------------- | -------------
/bs help [command] | None | /bs help OR /bs help addserver | Display general help or specific help if a command is provided.
/bs addserver <server>  | /bs addsv <server> | /bs addserver lobby01 | Adds a server to the server list. It must be a server on your BungeeCord config..
/bs removeserver<server>  | /bs removesv<server> | /bs removeserver lobby01 | Removes a server form the server list. It must be a server that is on the server list already.
/bs list  | None | /bs list | Lists all the servers on the server list. If you've changed them on the config file, reload it first. If you've changed it with a command, changes should be instant.
/bs setwaittimee <seconds> | /bs setwait <seconds> & /bs settime <seconds> | /bs setwaittime 5 | Sets the time to wait and let the plugin to kick all players before completely shutting down the server. During this process, no one can enter the server.
/bs setwaittimee <seconds> | /bs setwait <seconds> & /bs settime <seconds> | /bs setwaittime 5 | Sets the time to wait and let the plugin to kick all players before completely shutting down the server. During this process, no one can enter the server.
/bs setleave <message> | None | /bs setleave &cYou've been kicked to a lobby. | Sets the leave message. Supports color codes.
/bs setstop <message> | None | /bs setstop &cThe server is shutting down. Try again in a bit. | Sets the stop message, sent to players when trying to join while the server is shutting down. Supports color codes.
/bs reload | None | /bs reload | Reloads the config file to apply changes.


### Help with commands
If you need help with anything, open an issue on GitHub [here](https://github.com/JDevMC/BetterShutdownReloaded/issues), PM me on Spigot [here](https://www.spigotmc.org/members/joserex65.15664/) or leave a message on the discussion thread [here](https://www.spigotmc.org/threads/bettershutdown-reloaded.206931/). 