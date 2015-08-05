# About

Aloha, now that you are reading this, i think you'd like to know more about the __ts3observer__.

This tool's target is to observe your TeamSpeak3 server and manage clients, groups and channels the way you wish. To make this task(s) nice and easy, the ts3observer will work with plugins. Every plugin should cover one specific topic.

# Installation

The tool is currently tested on linux _([Debian 7] and [Ubuntu 14.04] or higher)_. Windows has not been tested yet.

The Installation is really simple, all you do is pull the project, install some dependencies, configure the config skeleton and run the `ts3observer.py` file with python or directly from bash.

```sh
git clone https://github.com/HWDexperte/ts3observer.git
cd ts3observer
cp conf/ts3observer.yml.skel conf/ts3observer.yml
vi conf/ts3observer.yml # Edit this file to your needs

python ts3observer.py run
# or
./ts3observer.py run
```
To update ts3observer, just pull again. All your local configuration files will be ignored by git. But make sure that new config entries will be updated ;)
```sh
git pull origin master
```

# Configuration

You configure this tool using yaml! _Yay_

All configuration files are in the `conf/` folder. The global config for the behavior of the ts3observer itself is called `conf/ts3observer.yml`.

You MUST completely configure this file to ensure that the ts3observer works like you want to. Every part of the config should be self explaining. If you have questions, read the comments above every entrie first.


> It's recommended to run *ts3observer* locally (on the server where the teamspeak-server is running). Otherwise you should add the hostaddress of this tool to teamspeaks `query_ip_whitelist.txt`

# Usage

The usage of the tool is explained quickly. Simply type `./ts3observer.py -h` and you'll get an up-to-date help of all command line arguments like this:

```bash
me@localhost:~/ts3observer$ ./ts3observer.py -h
usage: ts3observer.py [-h] [-v] [-q] [-g] [-d] {utils,run,version} ...

positional arguments:
  {utils,run,version}
    utils              Need some help?
    run                Run the ts3observer
    version            Shows the ts3observer version

optional arguments:
  -h, --help           show this help message and exit
  -v, --verbose        Increase verbosity for debugging purpose
  -q, --quiet          Only show messaged if there is an critical Exception
  -g, --graphical      Run the ts3observer as Gui
  -d, --dev            Run in developer modus
```

[Debian 7]:http://www.debian.org/
[Ubuntu 14.04]:http://www.ubuntu.com/
[Feature]:https://github.com/HWDexperte/ts3observer/wiki/Features
