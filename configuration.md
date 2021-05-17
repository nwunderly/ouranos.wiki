### Configuration


#### Setup

To initialize the server's config, use the `?init` command. The server's configuration should now be accessible through the `?config` command.
`?help config` gives a breakdown of the subcommands used to edit the server's configuration.


#### Config options

`?config`\
View the server's configuration.

`?help config` or `?config --help`\
View the configuration command's help message.\
This contains all of the configuration subcommands.

`?config prefix [new_prefix]`\
Set the server's prefix.

`?config modlog-channel [channel]`\
Set the server's modlog channel.\
This is recommended in order to use Ouranos for mod actions. While most mod actions should work without it,
temporary mod actions will not be tracked in the bot's database without a configured modlog channel.

`?config mute-role [role]`\
Set the server's mute role. This is required in order to mute a user.

`?config admin-role [role]`\
Set the server's administrator role.\
Admins can edit the server's configuration. By default, server admins are anyone with the `Administrator` permission.

`?config mod-role [role]`\
Set the server's moderator role.\
By default, mods are anyone with the `Manage Server` permission. Mods have access to all moderation and modlog commands.

`?config dm-on-infraction [y|n]`\
Setting that determines whether the bot sends a DM to a user notifying them when they receive an infraction.\
This accepts most boolean arguments, i.e. 0/1/true/false/yes/no/y/n
