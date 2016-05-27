### ‼️ This page uses two external projects. Please send issues accordingly. ‼️ 

---

**(This is in the development stage. Not in an official release yet.)**

It is a common request to have Imagr run without the need for a NetBoot or web server. This page will use external tools in order to do just that. The main advantage to running Imagr off of an external drive is the usage of USB 3.0 or Thunderbolt drives which have the potential to achieve much faster speeds than gigabit ethernet and it is self contained.

It is possible to create an external drive with both [AutoImagrNBI](https://macmule.com/projects/autoimagrnbi/) and [NBICreator](https://github.com/NBICreator/NBICreator). Steps for both projects will be below.

**Special Notes:** 
* When using local file resources make sure the URL has the triple forward slash. IE: `file:///`
* Make sure and escape all spaces with `%20` this step is very important as Imagr passes some url resources to command line tools like `/usr/sbin/installer`.

## Table of Contents

- [AutoImagrNBI](#autoimagrnbi)
- [NBICreator](#nbicreator)
- Sample `imagr_config.plist` files:
  - [Sample AutoImagrNBI](#sample-autoimagrnbi)
  - [Sample NBICreator](#sample-nbicreator)

<!-- end toc -->


### AutoImagrNBI

AutoImagrNBI is an **external** project please make sure and view the the [latest docs](https://macmule.com/projects/AutoImagrNBI/) if you run into issues.


1. Download [AutoImagrNBI](https://github.com/macmule/AutoImagrNBI/releases/latest).

1. When you open AutoImagrNBI you will want to select an OS. This should be a clean restorable dmg, like something from [AutoDMG](https://github.com/MagerValp/AutoDMG).
  
  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/AutoImagrNBI-01.png]]

1. Now you will want to either Download or manually select your Imagr.app.
  
  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/AutoImagrNBI-02.png]]

1. Now you need to input a local path to your imagr_config.plist. IE: `file:///Users/Shared/imagr/imagr_config.plist`. Once your URL has been typed make sure and click "enter". 
  
  **Note:** This path can be relative to the external boot drive or an absolute path can be used. It is best to use absolute paths when possible.
  
  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/AutoImagrNBI-03.png]]

1. Click on the "Options" button in the lower left corner and navigate to the "Advanced" tab. Make sure the "Create A Restorable DMG" checkbox is enabled.
  
  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/AutoImagrNBI-04.png]]

1. All other settings are optional, modify to your taste. Click the "Build" button to start the creation process. You will need to enter your administrative credentials in the following popup.
  
  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/AutoImagrNBI-05.png]]

1. When your build is complete your "NetBoot.restorable.dmg" file can be restored to a external drive via Disk Utility or via the `asr` command line tool.

1. Copy necessary files to your external drive to make your drive self contained. Your external drive might look like below:

    ```bash
    bash-3.2$ tree /Volumes/imagr/Users/Shared/imagr
    /Volumes/imagr/Users/Shared/imagr
    ├── imagr
    │   ├── images
    │   │   ├── Install10.11.4.pkg
    │   │   └── osx_updated_160129-10.11.3-15D21.hfs.dmg
    │   ├── imagr_config.plist
    │   ├── packages
    │   │   ├── clearReg.pkg
    │   │   ├── create_admin_user.pkg
    │   │   └── munkitools-2.4.0.2625.pkg
    │   └── scripts
    │       └── my_awesome_script.sh
    ```

1. Make sure and view the `imagr_config.plist` sample for [AutoImagrNBI](#sample-autoimagrnbi).



### NBICreator

NBICreator is an **external** project please make sure and view the the [latest docs](https://github.com/NBICreator/NBICreator/wiki) if you run into issues. 

1. Download [NBICreator](https://github.com/NBICreator/NBICreator/releases/latest). You'll want a BETA version that supports the file:/// url [here](https://github.com/NBICreator/NBICreator/pull/21#issuecomment-210326391).

1. When NBICreator opens select the "Imagr" tab.

1. Select your source. 

  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/NBICreator-01.png]]

1. Under the "General" sub-menu, change the name of your NBI to "external_drive". We do this so we don't accidentally upload this NBI to a NetBoot server.

  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/NBICreator-02.png]]

1. Under the "Templates" drop-down select "Save As...", or make a new template if you have already created templates before.

  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/NBICreator-03.png]]

1. Name your template.

  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/NBICreator-04.png]]

1. Under the "Debug" sub-menu, it is recommended to enable the "Make NetInstall images Read/Write" option and the "Include Console.app".

  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/NBICreator-05.png]]

1. Under the "Imagr" sub-menu make sure and add your "Configuration URL". An example URL could be `file:///Volumes/Image%20Volume/imagr/imagr_config.plist`. This menu will also allow you to choose your Imagr version.

  **Note:** NBICreator is making a NetInstall set so the Volume name will show up as "Image Volume" when booted from the drive. At this time, NBICreator has beta support for `file:///` type urls located [here](https://github.com/NBICreator/NBICreator/pull/21#issuecomment-210326391).

  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/NBICreator-06.png]]

1. Under the "Post-Workflow" sub-menu you should select your external drive and rename it to `Image Volume`.

  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/NBICreator-07.png]]

1. All other settings are optional, modify to your taste. Click the "Build" button to start the creation process. NBICreator will make a valid NetInstall NBI and make your external drive bootable by restoring the NetInstall set. 

  [[https://github.com/clburlison/imagr/blob/allow_local_files/img/NBICreator-08.png]]

1. Copy necessary files to your external drive to make your drive self contained. Your external drive might look like below: 

    ```bash
    bash-3.2$ tree /Volumes/Image\ Volume/
    /Volumes/Image\ Volume/
    ├── NetInstall.sparseimage
    ├── System (hidden)
    │   └── Library
    │       ├── Caches
    │       │   └── com.apple.kext.caches
    │       │       └── Startup
    │       │           └── prelinkedkernel
    │       └── CoreServices
    │           ├── PlatformSupport.plist
    │           └── boot.efi
    ├── imagr
    │   ├── images
    │   │   ├── Install10.11.4.pkg
    │   │   └── osx_updated_160129-10.11.3-15D21.hfs.dmg
    │   ├── imagr_config.plist
    │   ├── packages
    │   │   ├── clearReg.pkg
    │   │   ├── create_admin_user.pkg
    │   │   └── munkitools-2.4.0.2625.pkg
    │   └── scripts
    │       └── my_awesome_script.sh
    └── usr (hidden)
        └── standalone
            └── i386
                └── boot.efi
    ```

1. Make sure and view the `imagr_config.plist` sample for [NBICreator](#sample-nbicreator).


### Sample AutoImagrNBI


Sample `imagr_config.plist` for AutoImagrNBI with your stored Imagr data stored in '/Users/Shared/imagr' on your external drive.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>workflows</key>
    <array>
      <dict>
        <key>name</key>
        <string>Test install</string>
        <key>restart_action</key>
        <string>none</string>
        <key>description</key>
        <string>This is will install stuff from a file:/// resource</string>
        <key>components</key>
        <array>
          <dict>
            <key>type</key>
            <string>image</string>
            <key>url</key>
            <string>file:///Users/Shared/imagr/images/osx_updated_160129-10.11.3-15D21.hfs.dmg</string>
          </dict>
          <dict>
            <key>type</key>
            <string>package</string>
            <key>url</key>
            <string>file:///Users/Shared/imagr/packages/admin_user.pkg</string>
            <key>first_boot</key>
            <true/>
          </dict>
          <dict>
            <key>type</key>
            <string>script</string>
            <key>url</key>
            <string>file:///Users/Shared/imagr/scripts/my_awesome_script.sh</string>
            <key>first_boot</key>
            <false/>
          </dict>
          <dict>
            <key>type</key>
            <string>script</string>
            <key>content</key>
            <string>#!/bin/bash
  echo "&lt;"
  echo "{{target_volume}}"
  /usr/bin/touch "{{target_volume}}/some_file"</string>
          </dict>
        </array>
      </dict>
    </array>
  </dict>
</plist>

```

### Sample NBICreator

Sample `imagr_config.plist` for NBICreator with your stored Imagr data stored in an 'imagr' folder on the root of your external drive.


```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>workflows</key>
    <array>
      <dict>
        <key>name</key>
        <string>Test install</string>
        <key>restart_action</key>
        <string>none</string>
        <key>description</key>
        <string>This is will install stuff from a file:/// resource</string>
        <key>components</key>
        <array>
          <dict>
            <key>type</key>
            <string>image</string>
            <key>url</key>
            <string>file:///Volumes/Image%20Volume/imagr/images/osx_updated_160129-10.11.3-15D21.hfs.dmg</string>
          </dict>
          <dict>
            <key>type</key>
            <string>package</string>
            <key>url</key>
            <string>file:///Volumes/Image%20Volume/imagr/packages/admin_user.pkg</string>
            <key>first_boot</key>
            <true/>
          </dict>
          <dict>
            <key>type</key>
            <string>script</string>
            <key>url</key>
            <string>file:///Volumes/Image%20Volume/imagr/scripts/my_awesome_script.sh</string>
            <key>first_boot</key>
            <false/>
          </dict>
          <dict>
            <key>type</key>
            <string>script</string>
            <key>content</key>
            <string>#!/bin/bash
  echo "&lt;"
  echo "{{target_volume}}"
  /usr/bin/touch "{{target_volume}}/some_file"</string>
          </dict>
        </array>
      </dict>
    </array>
  </dict>
</plist>

```