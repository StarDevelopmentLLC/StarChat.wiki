This is the admin command that allows configuration and control over different aspects of the plugin
Base Permission: starchat.command.admin
# /starchat save
Permission: starchat.command.admin.save  
This command saves the current changes to the files. This will do both the config.yml and the channels
# /starchat reload
Permission: starchat.command.admin.reload  
This command reloads the in memory config settings with the ones from the files. This does not save anything before doing that. 
# /starchat setconsolenameformat|setcnf \<format>
Permission: starchat.command.admin.setconsolenameformat  
This sets the format used for the console name to `<format>`
# /starchat setprivatemessageformat \<format>
Permission: /starchat.command.admin.setprivatemessageformat  
This sets the format used for private messaging to `<format>`
# /starchat setuseplaceholderapi \<true|false|yes|no>
Permission: /starchat.command.admin.setuseplaceholderapi  
This sets if the plugin will use PlaceholderAPI . This only matters if PlaceholderAPI is detected
# /starchat setusecolorpermissions\<true|false|yes|no>
Permission: /starchat.command.admin.setusecolorpermissions  
This sets if the plugin will use the color permissions from StarCore's ColorHandler
# /starchat list
Permission: starchat.command.admin.list  
No arguments will print a help message
## /starchat list all
Permission: starchat.command.admin.list.all  
This command will list all registered chat spaces
## /starchat list channels
Permission: starchat.command.admin.list.channels  
This command will list all registered channels
## /starchat list rooms
Permission: starchat.command.admin.list.rooms  
This command will list all registered rooms
## /starchat list conversations
Permission: starchat.command.admin.list.conversations  
This command will list all registered conversations
## /starchat setplayerchatfocus|setplayerfocus|setfocus \<player> \<chatspace>
Permission: starchat.command.admin.setplayerchatfocus  
Sets `<player>`'s focus to the chat space `<chatspace>`
# /starchat channel
Permission: starchat.command.admin.channel  
Not providing arguments will print a help message
## /starchat channel create \<name>
Permission: starchat.command.admin.channel.create  
This will create a new channel of the name `<name>`
## /starchat channel \<channelName> delete
Permission: starchat.command.admin.channel.delete  
Deletes the channel `<channelName>`
## /starchat channel \<channelName> set \<setting> \<value>
Permission: starchat.command.admin.channel.set
Sets the `<setting>` to `<value>` of the channel `<channelName>`  
Tab Completion exists for `<setting>`, refer to that for a full and up-to-date list of them
# /starchat setusestaffchannel \<true|false|yes|no>
Permission: starchat.command.admin.setusestaffchannel  
Sets if the staff channel is used
# /starchat renameglobalchannel <newName>
Permission: starchat.command.admin.renameglobalchannel  
Renames the global channel to `<newName>`.  
This safer as it accounts for all places where the global channel things are, including the files themselves