Custom commands provide additional or custom functionality to tst. It is an appropriate way to experiment with new commands before they are definitely added to the code base. Or to add really customised functionality to some specific use or environment.

## Internal vs External Commands

There are two types of commands in tst: internal and external. An internal command is a function invoked from within the running process of `tst`. An external command, on the other hand is a completely independent script that is invoked by `tst` in a separate process. Internal commands are usually faster to run, but are limited to be written as a python function. External commands can be slower, but can be written in any programming language (limited only by the environment in which they will run). Both types of commands have access to `tst` services, so they can be easily integrated to the rest of the suite.

## How to install custom commands

Distributable custom commands are supposed to be hosted in GitHub as gists. To install a custom command use the `install` tst command. The syntax is:
```
tst install <username:command>
```
Where `username` is the name of the GitHub user that provides the custom command code. And `command` is the name of the command the user wants to install. The installation will present a disclaimer and notify the user about the risks of installing third party software. To update the command files, just run the `install` command again. The same command can be run again to install updates of the code.

**Observation** The `install` command will not allow the installation of a command with the name of a standard tst command. 

## How to write your own internal commands

To write an internal command create a python script containing a single function named `tst_*`, where `*` stands for the name of the command you want to provide. The function must receive a single parameter: `args` which is the list of arguments typed by the user in the command line. The only expected behaviour is that function finishes its execution successfully.

> (*In next release*) The `tstjson` argument is a json like object containing information of the current directory where the command was executed (or `None` if is not a tst directory). And the `config` argument is a json object containing information about the user's tst installation.

## External commands

External commands are written in any language. In fact, some of the standard tst external commands are written in `bash` and some are being developed in other languages as well. To install an external command name the script according to the pattern `tst-*`. Observe that this the install will fail if the file is not named according to this convention. To install the command use:
```
tst custom tst-<command> [--overwrite]
```
Again, observe that `tst` will infer this is an external command from the filename used.

Beware that if the command you provide is equal to any existing external command it will not overwrite the original command. To do this, use the `--overwrite` option.


## Installing and testing custom commands from files

You can install a command directly from its file. This makes it easier to install and test custom commands, before deploying them to GitHub. To install a custom command from its file, use:
```
tst install <filename>
```
Observe that the `install` command infers that the installation has to use a file because there is no `:` in its argument. However, observe that in this case, the argument is not the name of the command, but instead the filename. Despite this difference the file has to named according to the conventions: `tst_*.py` for internal commands and `tst-*` for external ones.


## Gist custom commands

If your command is developed and hosted as a gist in GitHub, then you can install the command directly from GitHub. This has the advantage that when the user runs a `tst update`, the command is also updated. Observe that `tst` expects your gist to be a single file. If a gist has more than one file, all of them will be downloaded and installed within the same directory, possibly overwriting files of other commands. A way to circumvent this problem is to use the name of the command as prefix in all files except the base one that must be named `tst-*`. To add a gist custom command use:
```
tst custom [internal|external] username:command
```
Once more, `tst` will infer that this is a gist hosted command from the command line above. If the third argument has a colon (`:`) tst infers it is a gist hosted command. The part before the `:` is assumed to be the GitHub username and the part after the `:` is taken as a filename pattern to lookup the gist. Both internal (`tst_command.py`) and external (`tst-command`) are searched for. If both exist, `tst` will fail and notify that you need to use one of the options `internal` or `external` to indicate which is the command you want to install.

## Examples



## See also

A different customization of tst is possible using [[plugins]]. With plugins you can customize the behavior of the `test` command, through hook functions that can be run before or after each test. This allows the user to provide a completely customized testing routine.

