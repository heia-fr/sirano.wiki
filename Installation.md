# Installation
The goal of this chapter is to install the Sirano application. In order to simplify this, Sirano provides an installer.

## Requirements
The commands proposed in this chapter works only on a Debian based machine and there are tested on Ubuntu 14.04 LTS (Trusty Tahr).

## Installer
The installer is a bash script that install all necessary packages and configure the application.

Open your command console and execute the following commands where you want to install Sirano:
```shell
git clone https://github.com/heia-fr/sirano.git --depth 1
cd sirano
sudo sh ./install.sh
````

If the first command is not working just install git with this command:
```shell
sudo apt-get install git
```

## Manual installation
The Sirano application can be installed manually on others system.

### System packages
List of system packages to install :
* Python 2.7
* Python pip
* thsark
* bower

### Python packages
The Python packages can easily be installed with pip command from the Sirano application folder :
```shell
sudo pip install -r requirements.txt
```

### Bower packages
To install the packages for the web report go to the folder `project/default/report/resources` and execute the command :
```shell
bower install
```

## Updater

There is no automatic updater at this time, but you can do it manually.

## Manual update

1. Backup the `projects` folder.
2. Delete the `sirano` application folder.
3. Install the new `sirano` version.
3. Manually merge your `default` project with the new `default` one, if you have changed it.
4. Restore all projects except the `default` project` into the `projects` folder.

## Other software
These sofware are not essential to run Sirano but they help to open some files and to do some tests.

### Wireshark
The default Ubuntu package is not really up to date and it can not open VoIP Calls Flow graph. Just install the latest stable version of Wireshark maintained by the Wireshark Developers team with the following commands :
```shell
sudo add-apt-repository ppa:wireshark-dev/stable
sudo apt-get update
sudo apt-get install wireshark
```

### Atom
Atom is a new text editor developed by GitHub, it is useful to edit YAML files and to have syntax highlighting for the patch files with the git-diff plugin.

To install Atom and the git-diff plugin execute the following commands :
```shell
sudo add-apt-repository ppa:webupd8team/atom
sudo apt-get update
sudo apt-get install atom
apm install language-diff
```

### KDiff3
KDiff3 can be used to compare files. The advantage compared to other similar software is that it can open files that contains portion of binary data like PCAP traces.

To install KDiff3 execute the command :
```shell
apt-get install kdiff3
```



