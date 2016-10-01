# `add`

Adds files to the activity. This command does not create nor checks whether the files exist in the directory. Thus, the `add` command can be issued either before or after the actual creation of the files in the filesystem. The [[commit]] command, however, will require that all files exist. You can run the [[status]] command to list missing files.

## Syntax
```
tst add [<modifier>...] filename...
```

Valid modifiers include: `secret` to make the files not available to assignments, which is the default value; `public` to make the files available to assignments; `executable` to make it executable; and `reference` to tag the files as model answers (or reference solutions to the problem).