This is a part of the private messaging system that comes by default from StarChat. They are both very similar in nature to each other wand work together.  
Both of these commands have permissions to allow server owners to control this ability
# Flag
Both the message and reply commands respect the following command flags
## Focus (-f)
Sets your current focus to the conversation (either newly created or existing)

# /message \<target> \<content>
Permission: starchat.command.message
This command sends `<content>` to the `<target>` in the format defined in the config file. This either creates or uses the existing conversation space to send the message. 
# /reply \<content>
Permission: starchat.command.reply
This command sends `<content>` to the last player to message or be messaged from. 