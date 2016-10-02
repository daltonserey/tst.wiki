Custom commands provide additional or custom functionality to tst. It is an appropriate way to experiment with new commands before they are definitely added to the code base. Or to add really customised functionality to some specific use or environment.

## Internal vs External Commands

Custom commands can be of two types: internal and external. An internal command is a function invoked from within the running process of the `tst` main script. An external command, on the other hand is a completely independent script that is invoked by `tst` in a separate process. Internal commands are usually faster to run, but are limited to be written as a python function. External commands can be written in any programming language (limited only by the environment in which they will run). Both types of commands have access to `tst` services and facilities, so they can be easily integrated to the rest of the suite.

## How to install custom commands

Custom commands are supposed to be hosted in GitHub as gists. To install a custom command use the `custom` tst command. The syntax is:
```
tst custom <username:command>
```
The `username` is the name of the GitHub user that provides the custom command code. And the `command` is the name of the command the user wants to install. The command will present a disclaimer and notify the user about the risks of installing third party software. The same command can be run again to install updates of the code. Beware that the `custom` tst command will not install any command with names already used by standard tst commands.

## How to install custom commands from local file

Custom commands can also be installed from code in a local file. The file must be named according to the following convention: files for internal commands must be named `tst_*.py`. External commands, on the other hand, must be named `tst-*` (observe that no extension is used). To install the command, use:


## How to write internal commands

To write an internal command write a python script that provides a function named `tst_*` (replace `*` by the actual name of the command to provide). The only expected behaviour is that function finishes its execution successfully. The function is invoked within a try except block and any exception will be reported as an error in the command itself. The function is passed three arguments: the list of the command line arguments passed to the command, the `tst.json` object and the tst config object. To add (or update) a custom internal command use:
```
tst custom filename.py
```
Observe that the fact that the command is internal is inferred by `tst` from the filename. First, it must have a `.py` extension. Second, it must have a function named `tst_*`within it. Observe that to work properly the script should not do any i/o at import time.

## External commands

External commands are written in any language. In fact, some of the standard tst external commands are written in `bash` and some are being developed in other languages as well. To install an external command name the script according to the pattern `tst-*`. Observe that this the install will fail if the file is not named according to this convention. To install the command use:
```
tst custom tst-<command> [--overwrite]
```
Again, observe that `tst` will infer this is an external command from the filename used.

Beware that if the command you provide is equal to any existing external command it will not overwrite the original command. To do this, use the `--overwrite` option.

## Gist custom commands

If your command is developed and hosted as a gist in GitHub, then you can install the command directly from GitHub. This has the advantage that when the user runs a `tst update`, the command is also updated. Observe that `tst` expects your gist to be a single file. If a gist has more than one file, all of them will be downloaded and installed within the same directory, possibly overwriting files of other commands. A way to circumvent this problem is to use the name of the command as prefix in all files except the base one that must be named `tst-*`. To add a gist custom command use:
```
tst custom [internal|external] username:command
```
Once more, `tst` will infer that this is a gist hosted command from the command line above. If the third argument has a colon (`:`) tst infers it is a gist hosted command. The part before the `:` is assumed to be the GitHub username and the part after the `:` is taken as a filename pattern to lookup the gist. Both internal (`tst_command.py`) and external (`tst-command`) are searched for. If both exist, `tst` will fail and notify that you need to use one of the options `internal` or `external` to indicate which is the command you want to install.

## Examples



## See also

A different customization of tst is possible using [[plugins]]. With plugins you can customize the behavior of the `test` command, through hook functions that can be run before or after each test. This allows the user to provide a completely customized testing routine.

