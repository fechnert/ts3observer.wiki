# About

Aloha, now that you are reading this, i think you'd like to know more about the __ts3observer__.

This tool's target is to observe your TeamSpeak3 server and manage clients, groups and channels the way you wish.

# Installation

The tool is currently tested on linux _([Debian 7] and [Ubuntu 14.04] or higher)_. Windows has not been tested yet.

The Installation is really simple, all you do is pull the project, install some dependencies, configure the config skeleton and run the `ts3observer.py` file with python or directly from bash.

```sh
git pull 
python run.py
# or
./run.py
```
To update ts3observer, just pull again. All your local configuration files will be ignored by git. But make sure that new config entries will be updated ;)
```sh
git pull origin master
```

# Configuration

You configure this tool using yaml! _Yay_

#### The Header
```yaml
global:
  work_interval: 1
  telnet:
    host: localhost
    port: 10011
    user: query_username
    pass: query_password
    serv: 1
```

The global section is the essential part to configure connection information and other global settings.

* __work_interval__ define the cycle in seconds.
* In the __telnet__ subsection, you specify the settings for the TeamSpeak3 server query.
  * __host__: hostname or domain of the server
  * __port__: port your queryserver listens on
  * __user__: username of a user with serverquery admin right
  * __pass__: query password of this user
  * __serv__: number of virtual servers you wish to observe

> It's recommended to run *ts3observer* locally (on the server where the teamspeak-server is running). Otherwise you should add the hostaddress of this tool  to the `host_whitelist`


#### The Features
```yaml
features:
  Base:
    # [...]
  UsernameBlacklist:
    # [...]
  IdleManagement:
    # [...]
```
Every [Feature] has the same header, the toggle to enable it and the white- and blacklist part for users and channels.

After that, the feature-specific configuration starts. To read more about this, continue [here](https://github.com/HWDexperte/ts3observer/wiki/Features#global-feature-configuration).


# Usage

[Debian 7]:http://www.debian.org/
[Ubuntu 14.04]:http://www.ubuntu.com/
[Feature]:https://github.com/HWDexperte/ts3observer/wiki/Features
