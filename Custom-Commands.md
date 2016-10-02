Custom commands provide additional or custom functionality to tst. It is an appropriate way to experiment with new commands before they are definitely added to the code base. Or to add really customised functionality to some specific use or environment.

## Internal vs External Commands

An internal command is a function invoked from within the running process of the `tst` main script. An external command, on the other hand is a completely independent script that is invoked by `tst` in a separate process. Internal commands are usually faster to run than external processes, but are limited to be written in python as a function. External commands can be written in any programming language (limited only by the environment in which they will run). Both types of commands have access to `tst` services and facilities, so they can be easily integrated to the rest of the suite. 

## Internal commands

To write an internal command write a python script that provides a function named `tst_*` (replace `*` by the actual name of the command to provide). The only expected behaviour is that function finishes its execution successfully. The function is invoked within a try except block and any exception will be reported as an error in the command itself. The function is passed three arguments: the list of command line arguments passed to the command, the tst config object and the `tst.json` object.

To add (or replace) your custom internal command use:
```
tst custom internal filename
```

To remove a custom internal command use:
```
tst custom remove filename
```

**Observation**. A different customization is possible using [[plugins]]. With plugins you can customize the behavior of the `test` command, through hook functions that can be run before or after each test. This allows the user to provide a completely customized testing routine.

## External commands

External commands are written in any language. In fact, some of the standard tst commands are written in `bash` and some are being developed in other languages as well. All you need to write an external command is provide the name of the script following the pattern `tst-*`. Then, type the command:
```
tst custom external filename
```

## Gist custom commands

If your command is developed as a gist in GitHub, then you can install the command directly from GitHub. This has the advantage that when the user performs an update, the file is installed and updated together with the rest of the commands. To add a managed custom command change the filename in the commands above by a string in the format `username:gistname`.