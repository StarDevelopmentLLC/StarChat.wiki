StarChat supports PlaceholderAPI as a soft-dependency, meaning you do not have to have PlaceholderAPI on the server, but StarChat will detect it and use it, however you can configure if StarChat will use PlaceholderAPI in the config.yml  
StarChat also has some default placeholers that it will replace. {displayname} will replace it with the Console DisplayName setting (in config,yml) or with the player display name in the format {prefix}{name}{suffix}. You can also use these placeholders and it will work as well.  
%starchat_space% - This placeholder is for getting the normalized name of the space that the player is in. (All lower case, spaces are underscores, no colors)  
%starchat_space_display% - The displayname of the chat space that the player is focused on.
