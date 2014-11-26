# About Features

Every task the __ts3observer__ can/should do, is encapsulated in Features.

Features work and think independent of each other, can be enabled or disabled independent and have unique white- and blacklist configurations.

#### Global feature configuration

Every Feature has the same configuration header. For example, i'll use the [UsernameBlacklist]-Feature:
```yaml
UsernameBlacklist:
  enable: True

  # [...]
```
The __enable__ value is used to enable or disable the Feature.  
Disabled Features are ignored and won't even be imported.

As i mentioned before, Features can manage clients, groups __and/or__ channels.  
To configure a feature to only affect a list of channels, or on the other way, exclude some channels or clients or groups etc. from being affected, every feature has a white- and blacklist part.

For example, i want my Feature to affect the channels 12, 26 and 45, but exclude the admin-client and my VIP-group _(id=8)_, the config looks like this:
```yaml
UsernameBlacklist:
  enable: True

  channel_whitelist: [12, 26, 45]
  group_blacklist: [8]
  client_blacklist:
    - 0walCpTpCG74d0qDBtEyn5PMKpI=
```
Or i wish to only affect my guest-group _(id=2)_ but exclude a special friend:
```yaml
# [...]
group_whitelist: [2]
client_blacklist:
  - 32alCpTpCG74h0qDBtqynHuf69L=
```
But what you __can't__ do is to specify a white- and blacklist for the same subject, like this:
```yaml
# [...]
channel_whitelist: [5, 8, 12, 16]
channel_blacklist: [1, 5, 12]
```
Because that's dumb ... but __ts3observer__ will warn you about this ;)

The complete set of white- and blacklist notations is here:
```yaml
channel_whitelist: []
channel_blacklist: []
cgroup_whitelist: []
group_blacklist: []
client_whitelist: []
client_blacklist: []
```

# UsernameBlacklist

# IdleManagement

# MusicbotDetect


[UsernameBlacklist]:https://github.com/HWDexperte/ts3observer/wiki/Features#usernameblacklist