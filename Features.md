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

# UsernameBlacklist

# IdleManagement

# MusicbotDetect


[UsernameBlacklist]:https://github.com/HWDexperte/ts3observer/wiki/Features#usernameblacklist