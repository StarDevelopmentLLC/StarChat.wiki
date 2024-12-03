Command that clears the chat based on the config settings. 

# /clearchat
Permission: starchat.clearchat
Clears the chat based on config settings
## Flags
This command has four flags that can be used to override config settings  
If the flags are not there, or the command sender does not have permission, then the config value is used instead
### Randomize (-r)
Permission: starchat.clearchat.flags.randomize
If this flag is present, it will randomize the number of times the character exists in each line. This prevents chat mods/clients from combining them into one. 
### Line Amount (-a)
Permission: starchat.clearchat.flags.amount
This flag is a complex flag, meaning you must provide a value immediately following this flag, for example `/clearcht -a 30`. This flag controls how many lines are sent to each player. 
### Line Character (-c)
Permission: starchat.clearchat.flags.character
This flag allows you to specify a character to have. If you are using a space, please have double quotes (`"`) around the space itself. This is due to how Spigot/Paper parses commands
### Bypass Override (-bo)
Permission: starchat.clearchat.flags.bypassoverride
This flag if present, will override the bypass permission and still send the clear chat messages to EVERYONE, including those with the bypass permission. 