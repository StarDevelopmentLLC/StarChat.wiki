These are some pretty important concepts for StarChat
# ChatSpace
ChatSpaces is the parent concept for everything within StarChat. ChatSpace itself is an interface that allows full flexibility. This controls what the minimum functionality is needed for a ChatSpace
# ChatChannel
ChatChannels are server-controlled spaces that are permission controlled for who can and cannot see and send messages. ChatChannels can be created and configured by the in-game commands (See commands), or by using a yml file. You can just copy an existing file and change it to what you want if you don't want to do things in game. Or you can create the channel using a command, as this will generate a default file for you to modify.
# ChatRooms
ChatRooms are plugin-controlled spaces that have their own way of handling who can and cannot see and send messages. The default implementation uses a "member" type system with a permission enum. This behavior can be overridden though, but only by plugins that depend on StarChat. StarChat does not provide a way to create chatrooms directly, but will detect them. This is mainly due to the nature of idea behind the chatrooms.
# Private Messages
Private messages are actually controlled using a ChatSpace implementation. This is for a feature explained futher down, and a few planned features that are not yet implemented. However, on the surface, they behave the way that you expect, you have a message and reply commands. The implementation of the private messages allows you to message and reply to the console.
# Chat Focus
Each player has a chat focus, which is what space that the player is speaking in when they type in normal chat. This can be overridden by using commands (Like /msg, /reply). This can be set via a command (See commands), or plugins can automatially set this during execution.