The `checkout` command allows a user to download all files of an assignment, activity, group or event. The command requires a single argument, the identification of the assignment or activity, which is an integer identifier or a name. If you use a name and there is more than one object named the same, the command will give you a list of alternatives and respective indexes to choose among the alternatives. To actually choose one of them, run the command again, adding the proper `--index` (or `-i` to make it shorter) argument.

The command can also be run without arguments within the directory of a tst object. In this case, tst will update the local copy from the server. If the local copy has been changed, however, it will require a `--overwrite` option to discard and overwrite any local changes.

## Syntax

    tst checkout [<id>|<name>] [--index|-i <index>]
    tst checkout
    tst checkout --overwrite

## Semantics

The command will create a directory, using the `id` or `name` given, and put all files of the object inside the directory. If the command is run within an existing tst directory, it will update the contents, but not create another directory. 