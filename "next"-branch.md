# ALMOST 100% CC-ESSENTIALS REWRITE

Goals:
- More flexibility, no need the full cc-essentials plugin to use a module based on it  
    cc-essentials and all its module (including cc-essentials-plugin) will now be based on cc-essentials-lib

- Full UUID support (<1.7 drop), cc-essentials actually doesn't support name changes.

- Simplify everything, increase readibility: easier access to player's config values (CCEssentialsPlayer class?), more flexible methods in CCEssentialsLibrary

- Make cc-essentials-lib be the base of all CartoonCraft plugins, nomatter if the the server uses cc-essentials or not

- Less copy-paste (take a look at TellCommand class... LOLOLOLOLOL)


# What is done

- Changed cc-essentials-plugin package name
- Moved cc-essentials-plugin/CCCommand to cc-essentials-lib/CCEssentialsLibrary, made all methods static
- Config files are now named with UUIDs