## Table of Contents

- [Makefile](#makefile)
- [Custom STARTTERMINAL](#custom-startterminal)


<!-- end toc -->

## Makefile

The included [``Makefile``](https://github.com/grahamgilbert/imagr/blob/master/Makefile) has a handful of defaults that you might wish to override. Although, you can do this via command line arguments it is much easier to do so with the creation of a ``config.mk`` file. This file needs to be located at the root of this project next to the ``Makefile``.


* ``URL`` - The URL to your Imagr Configuration plist.
* ``REPORTURL`` - The URL for [[reporting|reporting]].
* ``APP`` - The path to your macOS installer.
* ``OUTPUT`` - The output path of your NBI file.
* ``NBI`` - The output name of your NBI file.
* ``AUTONBIURL`` - The URL where AutoNBI can be found. Override this if you want to use a different version of AutoNBI.
* ``FOUNDATIONPLISTURL`` - The URL where FoundationPlist can be found. Override this if you want to use a different version of FoundationPlist.
* ``ARGS`` - Arguments passed to AutoNBI. Make sure and include ``--add-python`` at minimum as python is needed for Imagr. For a full list of available arguments visit [AutoNBI project page](https://github.com/bruienne/autonbi).
* ``BUILD`` - Variable to use the latest Github [release](https://github.com/grahamgilbert/imagr/releases) for building a Netboot set or local developmental code. Options: ``Release`` OR ``Testing``.
* ``VALIDATE`` - Validates your Imagr Configuration plist for formatting issues prior to building the NBI.
* ``INDEX`` - Configures NBImageInfo.plist with an Index value. Override this if you already have hosted NBIs.
* ``SYSLOG`` - Configures logging to a remote syslog server.  Transport options are ``UDP`` or ``TCP``, facility must be lower case.
* ``DMGPATH`` - A path to a local copy of the Imagr release DMG.
* ``STARTTERMINAL`` - Launch Imagr from Terminal inside your NBI. This is for testing/debug purposes.

The default values for all of the options above can be found in the [Makefile](https://github.com/grahamgilbert/imagr/blob/master/Makefile)

Sample ``config.mk``:

``` bash
URL="http://10.10.0.134/imagr_config.plist"
APP="/Applications/Install OS X Yosemite.app"
OUTPUT="/Volumes/data/temp"
NBI="MavImagr"
ARGS=--enable-nbi --add-python --default # Enable Netboot set, include python, set as default nbi
BUILD=Testing
INDEX="5555"
SYSLOG="syslog://10.10.0.134:514/?transport=UDP&facility=local7"
DMGPATH="/Users/my_user/Downloads/Imagr.dmg"
STARTTERMINAL=True
```

## Custom STARTTERMINAL
As of Imagr 1.4, you can now customize your `config.mk` file with the following:

``` bash
STARTTERMINAL=Custom
```

This will allow you embed a custom rc-imaging file for use with Imagr.

You will need to create a script named `custom` in the rc-imaging folder.
``` bash
ls -l ./imagr/rc-imaging
custom
terminal
imagr
```

This will allow you to setup your environment in ways beyond a standard imagr configuration.

Example:
``` bash
#!/bin/bash
OS=`/usr/bin/sw_vers -productVersion`
if [[ "$OS" == *10.13* ]]
  then
    defaults write /var/root/Library/Preferences/com.apple.DiskUtility.plist SidebarShowAllDevices -bool TRUE
fi
/bin/mkdir -p /Volumes/imagr
/sbin/mount -t smbfs //guest@10.10.10.10/imagr /Volumes/imagr
defaults write /var/root/Library/Preferences/com.grahamgilbert.Imagr.plist serverurl -string "http://10.10.10.10/imagr/config.plist"
/Applications/Utilities/Terminal.app/Contents/MacOS/Terminal
```

In this example we are doing the following:
- Showing all sidebar devices on Disk Utility if the NBI is 10.13.
- Creating an imagr folder and then mounting a guest assessable smb share
- Overriding the serverurl embedded in the NBI to a test url
- Opening Terminal

This then allows us to do something like running `/Volumes/imagr/Imagr/Contents/MacOS/Imagr` which then opens Imagr on that share. This is useful if you are working on an Imagr feature and don't want to continually rebuild your NBI.