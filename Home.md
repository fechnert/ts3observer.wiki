# About

Aloha, now you are reading this, i think you wish to know more about __ts3observer__.

This tool's target is to observe your TeamSpeak3-Server and manage Clients, groups and Channels the way you wish.

# Installation

The Tool is currently tested on linux _([Debian 7] and [Ubuntu 14.04] or higher)_. Windows isn't a subject yet ...

The Installation is really simple, you don't need a installation.  
Once you pulled the Project, you can simply run the `run.py` file with python or direct as bash.
```sh
python run.py
# or
./run.py
```
To update ts3observer, just pull again
```sh
git pull origin master
```

# Configuration

You configure this tool as simple as you make a sandwich. Because it's yaml! _Yay_

Okay seriously, the config is really clear.

#### The Header
```yaml
global:
  telnet:
    host: localhost
    port: 10011
    user: query_username
    pass: query_password
    serv: 1
```

The global section is the essential part to configure some connection informations or other stuff.

* In the __telnet__ subsection, you specify the stuff for the TeamSpeak3 server query.
  * __host__: hostname or domain of the server
  * __port__: port your queryserver listen on
  * __user__: username of a user with serverquery admin right
  * __pass__: query password of this user
  * __serv__: number of virtual server you wish to observe


#### The Features
```yaml
features:
  UsernameBlacklist:
    # [...]
  IdleManagement:
    # [...]
  MusicbotDetect:
    # [...]
```
I don't want to explain the configuration of features here a lot.  
Every [Feature] has the same header, the toggle to enable it and the white- and blacklist part for users and channels.

After that, the feature-specific configuration starts. To read more about this, continure [here](https://github.com/HWDexperte/ts3observer/wiki/Features#global-feature-configuration).


# Usage

[Debian 7]:http://www.debian.org/
[Ubuntu 14.04]:http://www.ubuntu.com/
[Feature]:https://github.com/HWDexperte/ts3observer/wiki/Features