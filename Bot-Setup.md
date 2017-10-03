# First time configuration

The first time you run the bot, it will generate a file called ```settings.json``` and place it in the root directory. You will need to edit this file before being able to properly use the bot.


## Bot owner

You should definitely configure this value correctly. There can only ever be one bot owner, and only the owner is able to execute some of the more dangerous commands.

```json
"bot owner": "YOUR_DISCORD_ID"
```

To get your discord ID, you have to right-click on your username in discord and select *Copy ID*. If this option is not available to you, then you have to first enable developer mode in the settings menu.


## Login data

You can configure the bot to either connect to a normal user account via e-mail/password:

```json
"login": {
  "email": "user@whatever.com",
  "password": "password",
  "method": "email"
}
```

or you can create a special bot account on discord, and use OAuth2 instead:

```json
"login": {
  "token": "OAuth2 token here",
  "method": "token"
}
```


## Command prefix

This is the default character to use for commands. The default prefix is the period (.), which means commands can be executed from discord by typing ```.ping```. Admins can change the prefix at any time within discord by using the ```.prefix``` command. What this value does is it specifies the default prefix to use whenever the bot joins a new server.

```json
"command prefix": {
  "default": "."
}
```


## Server authorization

By default, your bot will **NOT** interact with anyone when it joins a new server. Only the owner has the ability to enable/disable access to the bot. He does so by joining a server and typing ```.serverauth enable|disable``` to authenticate the bot for that particular server.

If you want to disable this behaviour and have the bot interact by default, you can change server authorization to "false":

```json
"server authorization": true
```


## Modules

Here's the fun part. Enabling modules.

### Module rules

The default behaviour is to load all general modules and all bot helper modules. This looks as follows:

```json
"modules": {
  "names": [
    "bot.*",
    "general.*"
  ]
}
```

The module name is ```path.filename.classname```, so for example, ```bot.help.Help``` is located in the folder ```modules/bot```, in a file called ```help.py```, which has a class called ```Help``` (capital H).

Admins have the ability to blacklist modules from discord (by using the ```.moduleblack``` command), however, when the bot joins a server, all loaded modules in the "names" group will be accessible by default. If a module is not loaded (i.e. is not in the "names" group in the settings.json file) then that module can never be loaded through discord. In other words: You control which modules are available by specifying them in settings.json.

If you only want to enable certain modules for certain servers, you can do this with the "whitelist" group:

```json
"modules": {
  "names": [
    "bot.*",
    "general.*"
  ],
  "whitelist": {
    "SERVER_ID": [
      "general.hug.Hug"
    ]
  }
}
```

Whitelisted modules change their default availability. If a module is whitelisted, it will only be available to servers it is whitelisted for, and can never be enabled in any other server. Also note that the whitelist has precedence over the general list. So in the example above, even though ```general.*``` loads the hug modules as a general module, the ```.hug``` command will only be available for SERVER_ID and no other server.

### Module paths

By default, all server data (such as logs, images, etc. etc.) are saved in the ```data``` folder. This folder can be changed with the entry:

```json
"modules": {
  "data": "path/to/store/stuff"
}
```

### Import paths

You can specify a list of directories from which to load modules. By default, all modules are located in ```modules/```. However, if you download thirdparty modules that are located elsewhere (say, under ```thirdparty/```, you can edit the following entry to tell the bot to search for modules there too.

```json
"modules": {
  "paths": [
    "modules",
    "/home/bot/thirdparty-modules"
  ]
}
```


