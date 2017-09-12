Typical troubleshooting tips for Imagr.

## Plist Validation
Most issues with your workflow configuration plist can be found by using the `validateplist` script. Details on the script can be found [Configuration Plist Validation](https://github.com/grahamgilbert/imagr/wiki/Workflow-Config#configuration-plist-validation).

## Logging

### Runtime logging
When Imagr is running, log information is sent to the system log. You can read log file by opening Terminal and using the following commands:

#### On 10.12 and later
```bash
log stream --style syslog --process "Imagr" --type log
```

#### Pre 10.12

```bash
tail -f /var/log/system.log
```

Ctrl+C will stop it.

It might be necessary to read the entire output with other commands like `cat`, `log output`, or the Console application if using NBICreator/AutoImagrNBI, in order to verify where an error might have occurred. 

If you are experiencing crashing, it is recommended you launch Imagr manually. The easiest way to do this is to add `STARTTERMINAL=True` to your `make` command when building the nbi and then launching Imagr manually by calling `/System/Installation/Packages/Imagr.app/Contents/MacOS/Imagr`.

### Post Image
After Imagr has completed any processes while in the NetInstall environment a LaunchDaemon will take care of installing any scripts, packages, or renaming the computer at first boot, if those settings were enabled in your [Workflow-Config](Workflow-Config). These operations are logged to:

```bash
/var/log/first-boot.log
```
