# About Features

Every task the __ts3observer__ can/should do, is encapsulated in Features.

Features work and think independent of each other, can be enabled or disabled independently and __can__ have unique white- and blacklist configurations.

### Global feature configuration

Every feature have this Base configuration available. The additional configuration for features is mentioned in the feature itself.

#### Selectors

As I mentioned before, Features can manage clients, groups __and/or__ channels.  
To configure features to only affect a list of channels or exclude some channels, clients or groups from being affected, every feature has a white- and blacklist part.

To define global rules, all features inherit from a __Base__-Feature. This Feature __must__ have the complete set of rules defined, empty or not. All other features __can__ overwrite specific rules.

For example, if I want all my features to listen on all channels except channel 4 and 6, feature ABC to exclude the admin-client and a friend and feature XYZ to only listen on my VIP-group _(id=8)_, my config would look like this:

```yaml
# [...]

Base:
  rules:
    channel_whitelist: []
    channel_blacklist: [4, 6]
    group_whitelist: []
    group_blacklist: []
    client_whitelist: []
    client_blacklist: []

ABC:
  enable: True
  rules:
    client_blacklist:
      - 0walCpTpCG74d0qDBtEyn5PMKpI=
      - 86HJg12nkL6512BJj24jkamnaOk=

XYZ:
  enable: True
  rules:
    group_whitelist: [8]
```
Or if I wish to only affect my guest-group _(id=2)_ but exclude a special friend:
```yaml
ABC:
  enable: True
  rules:
    group_whitelist: [2]
    client_blacklist:
      - 32alCpTpCG74h0qDBtqynHuf69L=
```
But what you __can't__ do is specify a white- and blacklist for the same subject __in the same feature__, like this:
```yaml
# [...]
channel_whitelist: [5, 8, 12, 16]
channel_blacklist: [1, 5, 12]
```
__ts3observer__ will warn you about this ;)

#### Actions

Now you know about how to build conditions to treat users. To actually treat them as you want, you need actions. Every action has different needed attributes to work properly. For a short overview about every available action and it's attributes, look here:

##### Kick
Used to kick a client.

| Parameter name | Allowed values | Description |
|----------------|----------------|-------------|
| reasonid       | 4 or 5         | Kick client from current channel (4) or from server (5) |

* __kick__
  * __reasonid__: kick a client from channel or from server  
_4_: Kick the client from his current channel into the default channel  
_5_: Kick the client from the server
  * __reason__: kickreason as string (maxlength: 80 chars)
* __move__
  * __to__: ChannelID (cid) to move to
  * __move_back__: boolean, should client moved back if contidions doesn't match
* __ban__
  * __time__: time to ban for. leave this empty for perm-ban
  * __reason__: ban reason as string (maxlength: 80 chars)


# The Features
## UsernameBlacklist

If you want to treat clients with an unwanted username in a special way, this feature is for you. It allows you to specify a list of [Regular Expressions] to execute actions on all matched clients.

## OnAway

## OnIdle

## OnMute

## OnDeaf

[UsernameBlacklist]:https://github.com/HWDexperte/ts3observer/wiki/Features#usernameblacklist
[Regular Expressions]:http://en.wikipedia.org/wiki/Regular_expression
