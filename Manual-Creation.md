Basic instructions for creating this NetInstall manually are located below. Xcode 6.0 or later will be needed.

1. Download and build Imagr.

	```
	$ bash
	$ git clone https://github.com/grahamgilbert/imagr.git
	$ cd imagr
	$ xcodebuild -configuration Release
	```

	We should now have a running copy of Imagr located in the build/Release folder.

1. Download AutoNBI.

	```
	$ curl -fsSL https://raw.githubusercontent.com/bruienne/autonbi/master/AutoNBI.py -o ./AutoNBI.py
	$ chmod 755 ./AutoNBI.py
	```
1. Download ``FoundationPlist.py`` to the current directory for AutoNBI.

	```
	$ curl -fsSL https://raw.githubusercontent.com/munki/munki/master/code/client/munkilib/FoundationPlist.py -o ./FoundationPlist.py
	$ chmod 755 FoundationPlist.py
	```

1. Create a Packages/Extras directory. We will store our ``Imagr.app``, configuration plist, and ``rc.imaging`` inside of this directory structure.

	```
	$ mkdir -p Packages/Extras
	```

1. Create a ``rc.imaging`` file inside of the Extras directory. This file is responsible for launching Imagr upon booting from our NetInstall. For more details regarding the ``rc.imaging`` file visit this [blog post](http://grahamgilbert.com/blog/2015/04/13/more-fun-with-autonbi/).

	```
	$ printf '%s\n%s' '#!/bin/bash' '/System/Installation/Packages/Imagr.app/Contents/MacOS/Imagr' > Packages/Extras/rc.imaging
	```

1. Copy ``Imagr.app`` into the Packages directory.

	```
	$ cp -r ./build/Release/Imagr.app ./Packages
	```

1. Create your [``com.grahamgilbert.Imagr.plist``](App-Config) file inside of the Packages directory.

1. Verify your directory structure looks correct.

	```
	├── AutoNBI.py
	├── Packages
	│   ├── Extras
	│   │   └── rc.imaging
	│   ├── Imagr.app
	│   └── com.grahamgilbert.Imagr.plist
	```

1. Set file permissions.

	```
	$ sudo chown -R root:wheel Packages/*
	$ sudo chmod -R 755 Packages/*
	```

1. Build your image. Make sure and change your Installer path to a valid OS X installer. For more details on AutoNBI visit the project [README](https://bitbucket.org/bruienne/autonbi/src).

	```
	$ sudo ./AutoNBI.py -e -p -s "/Applications/Install OS X Yosemite.app" -f Packages -d ~/Desktop -n Imagr
	```

	This process will take a few minutes to build the environment.