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

| Name        | Parameters     | Description |
|-------------|----------------|-------------|
| [kick]      | reasonid <br> reason | Kick a client |
| [ban]       | time <br> reason | Ban a client |
| [move]      | to <br> move_back | Move a client |
| [poke]      | message           | poke a client |
| [chat]      | targetmode <br> target <br> message | send a text message to client / channel / server |
| [notify]    | message           | send a message to user |
| [group_set] | sgid | Set the servergroup(s) of a client |
| [group_add] | sgid | Add a client to a servergroup |
| [group_del] | sgid | Delete a client from a servergroup |

For a deeper explanation of actions look [here](https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#actions)

# The Features
## UsernameBlacklist

If you want to treat clients with an unwanted username in a special way, this feature is for you. It allows you to specify a list of [Regular Expressions] to execute actions on all matched clients.

(Triggers if configured RegEx matches with `client_nickname`)

## MusicbotDetection

You need to notify a client if they're talking for 15 minutes straight (Like musicbots, because i've never met a person which talks with "*Continuous Transmission*")? Then this Feature is for you!

(Triggers if `client_idle_time` < 500)

## OnAway

(Triggers if `client_away` == 1)

## OnIdle

(Triggers if `client_idle_time > 1500)

## OnMute

(Triggers if `client_input_muted` == 1)

## OnDeaf

(Triggers if `client_output_muted` == 1)

[UsernameBlacklist]:https://github.com/HWDexperte/ts3observer/wiki/Features#usernameblacklist
[Regular Expressions]:http://en.wikipedia.org/wiki/Regular_expression
[kick]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#kick
[ban]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#ban
[move]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#move
[poke]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#poke
[chat]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#chat
[notify]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#notify
[group_set]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#group_set
[group_add]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#group_add
[group_del]:https://github.com/HWDexperte/ts3observer/wiki/Deeper-Configuration#group_del