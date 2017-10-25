The included [``Makefile``](https://github.com/grahamgilbert/imagr/blob/master/Makefile) has a handful of defaults that you might wish to override. Although, you can do this via command line arguments it is much easier to do so with the creation of a ``config.mk`` file. This file needs to be located at the root of this project next to the ``Makefile``.


* ``URL`` - The URL to your Imagr Configuration plist.
* ``APP`` - The path to your OS X installer.
* ``OUTPUT`` - The output path of your NBI file.
* ``NBI`` - The output name of your NBI file.
* ``AUTONBIURL`` - The URL where AutoNBI can be found. Override this if you want to use a different version of AutoNBI.
* ``FOUNDATIONPLISTURL`` - The URL where FoundationPlist can be found. Override this if you want to use a different version of FoundationPlist.
* ``ARGS`` - Arguments passed to AutoNBI. Make sure and include ``-p`` at minimum as python is needed for Imagr. For a full list of available arguments visit [AutoNBI project page](https://bitbucket.org/bruienne/autonbi/src/).
* ``BUILD`` - Variable to use the latest Github [release](https://github.com/grahamgilbert/imagr/releases) for building a Netboot set or local developmental code. Options: ``Release`` OR ``Testing``.
* ``VALIDATE`` - Validates your Imagr Configuration plist for formatting issues.
* ``INDEX`` - Configures NBImageInfo.plist with an Index value. Override this if you already have hosted NBIs.
* ``SYSLOG`` - Configures logging to a remote syslog server.  Transport options are ``UDP`` or ``TCP``, facility must be lower case.
* ``DMGPATH`` - A path to a local copy of the Imagr release DMG.

``` bash
# Defaults
URL="http://192.168.178.135/imagr_config.plist"
REPORTURL=none
APP="/Applications/Install macOS High Sierra.app"
OUTPUT=~/Desktop
NBI="Imagr"
DMGPATH=none
ARGS= --enable-nbi --add-python
BUILD=Release
AUTONBIURL=https://raw.githubusercontent.com/bruienne/autonbi/master/AutoNBI.py
AUTONBIRCNBURL=https://raw.githubusercontent.com/bruienne/autonbi/feature/ramdisk/rc.netboot
FOUNDATIONPLISTURL=https://raw.githubusercontent.com/munki/munki/master/code/client/munkilib/FoundationPlist.py
INDEX="5001"
VALIDATE=True
SYSLOG=none
TMPMOUNT="/private/tmp/imagr-mount"
STARTTERMINAL=False
```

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
```
