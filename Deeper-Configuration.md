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

| Parameter | Type | Values | Description |
|---|---|---|---|
| to | Int | | `cid` of target channel |
| move_back | Bool | | Should move back? |

### Poke

Poke linked client

| Parameter | Type | Values | Description |
|---|---|---|---|
| message | Str | | Message of poke |

### Chat

Send a chat message to client, channel or virtual server

| Parameter | Type | Values | Description |
|---|---|---|---|
| targetmode | Int | 1 <br> 2 <br> 3 | Send to client <br> Send to channel <br> Send to server |
| target | Int | `clid` <br> `cid` <br> `vid` | clid of client <br> cid of channel <br> vid of server |
| message | Str | | The Message to send |

### Notify

Send a textmessage to linked client

| Parameter | Type | Values | Description |
|---|---|---|---|
| message | Str | | The Message to send |

### Group_set

Set the servergroupgroup(s) of a client

| Parameter | Type | Values | Description |
|---|---|---|---|
| sgid | `int` or <br> `list` | | the servergroupid to set <br> a list of servergroupid's to set |

### Group_add

Add a client to a servergroup

| Parameter | Type | Values | Description |
|---|---|---|---|
| sgid | `int` | | The servergroupid to add to |

### Group_del

Delete a client from a servergroup

| Parameter | Type | Values | Description |
|---|---|---|---|
| sgid | `int` | | The servergroupid to delete from |