# About the deeper configuration

To explain the deeper configuration of some parts, this wiki was added.

## Actions

Esplain the configuration of actions

### Kick

Kick a player from channel or server with specific kick message

| Parameter | Type | Values | Description |
|---|---|---|---|
| reasonid  | Int | 4 <br> 5 | Kick from channel <br> Kick from Server |
| reason | Str | | Message to show at kick |

### Ban

Ban a player for a given time and a given reason from server

| Parameter | Type | Values | Description |
|---|---|---|---|
| time | Int | | Seconds to ban for |
| reason | Str | | Ban message |

### Move

Move a player to given channel and move back if needed

| Parameter | Values | Description |
|---|---|---|
| to | | `int` `cid` of target channel |
| move_back | | `bool` shoule move back? |

### Poke

Poke linked client

| Parameter | Values | Description |
|---|---|---|

### Chat
### Notify