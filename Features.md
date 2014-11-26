# About Features

Every task the __ts3observer__ can/should do, is encapsulated in Features.

Features work and think independent of each other, can be enabled or disabled independent and have unique white- and blacklist configurations.

#### Global feature configuration

Every Feature has the same configuration header. For example, i'll use the [UsernameBlacklist]-Feature:
```yaml
UsernameBlacklist:
  enable: True

  channel-whitelist: []
  channel-blacklist: []
  client-whitelist: []
  client-blacklist: []

  # [...]
```
The __enable__ value is used to enable or disable the Feature.  
Disabled Features are ignored and won't even be imported.

As i mentioned before, Features can manage clients __and/or__ channels.  
To configure a feature to only affect a list of channels or clients, or on the other way, exclude some channels or clients from being affected, every feature has a white- and blacklist part.

For example, i want the Feature to affect the channels 18, 12 and 45, but exclude the admin, the config looks like this:
```yaml
UsernameBlacklist:
  enable: True


  channel-whitelist: [18, 12, 45]
  client-blacklist:
    - 0walCpTpCG74d0qDBtEyn5PMKpI=
```

# UsernameBlacklist

# IdleManagement

# MusicbotDetect


[UsernameBlacklist]:https://github.com/HWDexperte/ts3observer/wiki/Features#usernameblacklist