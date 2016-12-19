Adds files to the activity. This command does not create nor checks whether the files exist in the directory. Thus, the `file` command can be issued either before or after the actual creation of the files in the filesystem. The [[commit]] command, however, will require that all files exist. You can run the [[status]] command to list missing files.

## Syntax
```
tst file [<public|private>] filename...
```

Files tagged `public` are delivered in assignments checkouts. Files `private` are delivered only to activity collaborators. The default value is private. This visibility can be changed using command [[set]].