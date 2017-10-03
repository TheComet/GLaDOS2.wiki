# Telling GLaDOS how to use your server

*This guide is intended for *server admins* (ask the bot owner to give you admin rights if you don't have them).*

So you just added GLaDOS to your server. Good for you. There are a few things an admin should know, because this bot offers server management features and moderation features that you will want to take advantage of.


## Help

You can get admin help at any time with the command

```
.adminhelp
```

*NOTE: Requires bot.help.Help to be loaded*

## Command Prefix

The default command prefix of GLaDOS is "." which means commands begin with this character (e.g. ```.help```)

Sometimes you might have multiple bots and they end up conflicting with each other. For this reason you can change the command prefix with:
```
.prefix !
```
This will cause all future commands on your server to start with !, e.g. ```!help```

*NOTE: Requires bot.prefix.Prefix to be loaded*


## Moderators

Generally, there should only be one server admin (maybe 2, if you really trust someone else enough). Admins have access to commands that can screw your server up big time, whereas moderators do not.

Moderators have the ability to ban people from using the bot, or to bless people, or mute people, that kind of stuff.

Admins can assign or remove moderator status to/from anyone with the commands
```
.mod <user> [user...]
.unmod <user> [user...]
```

*NOTE: Requires bot.permissions.Permissions to be loaded*

## Blacklisting modules

The bot owner has control over which modules are loaded for each server by default, but admins also have a say in which modules are allowed on their server and which ones aren't.

The relevant commands here are:
```
.modulelist
.modulewhite <name> [name...]
.moduleblack <name> [name...]
```

For example, if you don't want hugs on your server, you can disable the hug module by typing:
```
.moduleblack general.hug.Hug
```

*NOTE: Requires bot.modulemanager.ModuleManager to be loaded*

## Anti-spam / Muting

Most discord servers have a special role that, when assigned to a user, prevents said user from sending messages (sometimes also referred to as a "jail role" or "timeout role").

You can tell GLaDOS to automatically add this role to someone if they spam (here, "spam" means more than 5 messages in 10 seconds).

To set up the spam role, type:
```
.muterole <role name>
```

You can configure how long someone should be muted for when they trigger anti-spam detection with the following command. Specifying 0 hours means "forever" (this is also the default value).
```
.mutelength <number of hours>
```

And lastly, you can change the message that is printed when someone gets muted. Here you can use {0} and {1} to refer to the user and the date of unmuting, respectively. Example:
```
.mutemessage Sorry {0}, you were muted until {1}
```

If you want to disable anti-spam, you can type
```
.muterole none
```

*NOTE: Requires bot.mute.Mute to be loaded*

## Join/Leave messages

You can have the bot say something whenever a new user joins your server or whenever a user leaves your server. The commands for this are:
```
.addjoin <chanenl name> <message>
.addleave <channel name> <message>
```

With both of these commands, you can use {} to refer to the user joining or leaving. For example:
```
.addjoin general Welcome to my server {}! I hope you enjoy your stay!
```

To remove these messages again, you can use:
```
.rmjoin <channel name>
.rmleave <channel name>
```

To list the currently configured join/leave messages, use:
```
.lsjoin
.lsleave
```

*NOTE: Requires bot.joinleave.JoinLeave to be loaded*

## Announcements

It's possible to have the bot say something at a specific date, or repeatedly say something every X number of hours.

The commands:
```
.addannouncement <date|hours> <message>
.modifyannouncement <ID> <date|hours|message>
.rmannouncement <ID>
```

This example causes the message "I was born 50 years ago!" to be sent by the bot at 19:20 on the 28th May, 2040:
```
.addannouncement 2040-05-28 19:20 I was born 50 years ago!
```

This example causes the bot to say "meme" every 2 hours:
```
.addannouncement 2 meme
```

*NOTE: Requires bot.announcements.Announcements to be loaded*
