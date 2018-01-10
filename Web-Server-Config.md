# Mod Rewrite for Scripts

If you are hosting your Imagr masters/packages/scripts on a server that is already hosting other content, a mod_rewrite may be necessary to download items. Without a mod_rewrite, your Imagr clients may receive a 403 Forbidden result when attempting to pull down files.

One way to apply this mod_rewrite on an Apache web server is to create a file called `.htaccess` in the same folder as your scripts with the following content:

```
RemoveHandler cgi-script .py
```
