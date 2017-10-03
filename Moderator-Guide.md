# User moderation

*This guide is intended for bot moderators*

## Help

You can get help at any time by typing
```
.modhelp
```

*NOTE: Requires bot.help.Help to be loaded*

## User states

As of this writing, there are 3 states a user can be in.
1. banned
2. blessed
3. muted

**Banned** users cannot use the bot, but they can still send messages to discord.
**Blessed** users don't get punished for spamming commands (by default, all non-moderator users are not blessed).
**Muted** users are given the muted role and cannot send any messages to discord (if properly configured by the admin).

## Banning

To ban or unban someone, or to see who is banned, use one of the following
```
.ban <user> [user...] [duration in hours]
.unban <user> [user...]
.banlist
```

Example: This will ban the users Trash and Memer69 for 48 hours:
```
.ban @Trash @Memer69 48
```

The default ban length is 24 hours.

## Blessing

By default, if a user uses too many bot commands, he will be punished and the bot will ignore him for a while. Moderators, admins and owners are not affected by this. If a user is blessed, then he will also not be affected by this (but he could still potentially trigger anti-spam and get muted).

The relevant commands are:
```
.bless <user> [user...] [durationin hours]
.unbless <user> [user...]
.blesslist
```

The default bless length is 1 hour.

## Muting

For muting to work, the admin has to configure a mute role correctly (see [Server Configuration Guide](Server-Configuration-Guide) on how to do this).

Muted users cannot send messages to discord. You can mute users with the ```.mute``` command, and they will be automatically unmuted after the configured amount of time.

```
.mute <user> [user...] [duration in hours]
.unmute <user> [user...]
.mutelist
```

