This is the default configuration file. It is generated when you first run the plugin(or if the config file isn't found by the plugin). If you want some examples, scroll down.
```yaml
# In here, you'll need to place a list of servers the players will be kicked to
# The name of them should be the same as their names on your BungeeCord config
# You can place as many as you want, but make sure they all exist on your BC config
Servers:
 - lobby1
 - lobby2


# This is the message the player will see when they get sent to another server
# You can use color codes on this setting
LeaveMessage: '&cYou have been moved to a lobby server.'

# This is the message a player will see when they try to join while the server is stopping
# You can use color codes on this setting
StopMessage: '&cThis server is safely stopping. Please wait a few seconds for it to come back online.'

# This number is the amount of seconds the plugin uses to kick all players before stopping the server
# In some servers, the default option (5) may not be enough due to a large amount of players connected
# If you are experiencing problems with certain players that are not moved to a lobby before stopping
# Increase this number to a higher value, but remember not to put ridiculously high numbers.
WaitTime: 5
```

### Servers
It requires a list. All servers added in here must be a server on your BungeeCord config. They must be exactly the same. Capital letters included.

Example:
```yaml
# In here, you'll need to place a list of servers the players will be kicked to
# The name of them should be the same as their names on your BungeeCord config
# You can place as many as you want, but make sure they all exist on your BC config
Servers:
 - lobby01
 - lobby02
```
This wil cause the plugin to choose a random server from lobby01 or lobby02 when it has to send out a player to a lobby.

### Leave Message
```yaml
# This is the message the player will see when they get sent to another server
# You can use color codes on this setting
LeaveMessage: '&cHey, you've been kicked from the server because of a restart.'
```
This will cause the plugin to send a message that says 'Hey, you've been kicked from the server because of a restart' in red when they are sent to a lobby. For a full list of colors, visit the Minecraft wiki article about it by clicking [here](http://minecraft.gamepedia.com/Formatting_codes).

### Stop Message
```yaml
# This is the message a player will see when they try to join while the server is stopping
# You can use color codes on this setting
StopMessage: '&cThe sever is restarting. Why don''t you try again in a few minutes.'
```
This will cause the plugin to send a message to the player that says 'The sever is restarting. Why don''t you try again in a few minutes', also in red, when they try to join and the server is shutting down.

### Wait Time
```yaml
# This number is the amount of seconds the plugin uses to kick all players before stopping the server
# In some servers, the default option (5) may not be enough due to a large amount of players connected
# If you are experiencing problems with certain players that are not moved to a lobby before stopping
# Increase this number to a higher value, but remember not to put ridiculously high numbers.
WaitTime: 7
```
This setting is very important. It defines the amount of time the plugin can use to kick all players before shutting down. Setting it to 7, for example, will cause the following behaviour. When you stop the server, the plugin will stop that process. Start kicking everyone out of it. Then, when 7 seconds have passed, it will return to the shutdown process and shut the server down. 

If you're having problems with some players not being kicked out, increase this number. But be careful, don't but put really high numbers, or else it can cause problems. Also, don't put number lower than 5, as it may cause problems.

### Help with the configuration file
If you need help with the configuration file, open an issue on GitHub [here](https://github.com/JDevMC/BetterShutdownReloaded/issues), PM me on Spigot [here](https://www.spigotmc.org/members/joserex65.15664/) or leave a message on the discussion thread [here](https://www.spigotmc.org/threads/bettershutdown-reloaded.206931/).