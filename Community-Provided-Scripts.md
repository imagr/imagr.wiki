#### Extras
These scripts are admin provided to do common administrative tasks.

#### Munki
``` xml
<dict>
  <key>type</key>
  <string>script</string>
  <key>content</key>
  <string>#!/bin/sh
echo "***** Bootstrapping Managed Software Center ..... *****"
echo ""

/usr/bin/touch "{{target_volume}}/Users/Shared/.com.googlecode.munki.checkandinstallatstartup"

echo "***** Bootstrapping Managed Software Center - Done! *****"
echo ""
  </string>
</dict>
```

### Adding Bless NetBoot Servers
Starting with El Capitan, you can only bless to servers that are "trusted". In order to facilitate this, you can run a **first-boot false** script/package in your workflows. The following is an example of an embedded script.

Please note that this simple example will only work if your NBI was built with El Capitan 10.11.0 or higher.
```
<dict>
    <key>type</key>
    <string>script</string>
    <key>content</key>
    <string>#!/bin/bash
/usr/bin/csrutil netboot add 10.10.10.10
/usr/bin/csrutil netboot add 10.10.10.11
    </string>
    <key>first_boot</key>
    <false/>
</dict>
```

Alternatively, you could write a script and call it via URL or write a payload free package.


### Enabling System Integrity Protection
On November 2016, Apple accidentally shipped 13" and 15" MacBook Pros without System Integrity Protection (SIP) enabled. This simple script will re-enable the protection. Please note that this must be a **first-boot false** script/package in your workflows.

Please note that this simple example will only work if your NBI was built with El Capitan 10.11.0 or higher.
```
<dict>
    <key>type</key>
    <string>script</string>
    <key>content</key>
    <string>#!/bin/bash
/usr/bin/csrutil enable
    </string>
    <key>first_boot</key>
    <false/>
</dict>
```