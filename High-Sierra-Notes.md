The current master branch of Imagr supports running in macOS 10.13 High Sierra and restoring APFS volumes. However, the following should be noted when testing.

**Important!** When you restore an APFS disk image it will wipe the entire device, not just the partition you specify. For most users, this won't be an issue, but you should be aware of this if you use Imagr with multiple partitions.

## What needs testing?

The following need extensive testing prior to 10.13's release:

* Restoring both HFS and APFS images
* Running scripts at both during the Imagr run and during first boot
* Installing packages at both during the Imagr run and during first boot
* Partitioning and formatting disks

## Your nbi

Currently, it is only AutoNBI images that support booting into 10.13. This is the tool that is used during `make nbi`, but at present the 10.13 compatible version has not been merged into master, so you will need to pass the following into your `make` command:

```
make nbi build=Testing AUTONBIURL=https://raw.githubusercontent.com/bruienne/autonbi/feature/highsierra/AutoNBI.py
```

## Firmware

To be able to boot from a APFS formatted disk, the target Mac's firmware needs to be updated. An update package can be generated using the following script (thanks to Greg Neagle & Pepijn Bruienne for their work on this).

```
#!/bin/sh

/usr/bin/hdiutil mount /Applications/Install\ macOS\ High\ Sierra*.app/Contents/SharedSupport/InstallESD.dmg

/usr/sbin/pkgutil --expand /Volumes/InstallESD/Packages/FirmwareUpdate.pkg /tmp/FirmwareUpdate

/bin/mkdir -p /tmp/FirmwareUpdateStandalone/scripts

/bin/cp /tmp/FirmwareUpdate/Scripts/postinstall_actions/update /tmp/FirmwareUpdateStandalone/scripts/postinstall

/bin/cp -R /tmp/FirmwareUpdate/Scripts/Tools /tmp/FirmwareUpdateStandalone/scripts/

/usr/bin/pkgbuild --nopayload --scripts /tmp/FirmwareUpdateStandalone/scripts --identifier com.foo.FirmwareUpdateStandalone --version 1.0 /tmp/FirmwareUpdateStandalone/FirmwareUpdateStandalone.pkg
```

The resulting package should be used in a `package` component that is installed during the Imagr run (so `first_boot` should be `<false/>`) and installed prior to restoring your APFS image.

## Disk format

You should format any existing HFS disks as APFS using Disk Utility before restoring an APFS disk image into it.