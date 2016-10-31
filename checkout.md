> IMPORTANT. Remember that during the experimental phase, the `checkout` command is named `checkout2` to avoid problems with the original `checkout` command. In the near future, the two commands will be merged. See the documentation of the [[new checkout]].

The `checkout` command allows a user to download all files of an assignment, activity, group or event. The command requires a single argument, the identification of the assignment or activity, which is an integer identifier or a name. If you use a name and there is more than one object named the same, the command will give you a list of alternatives and respective indexes to choose among the alternatives. To actually choose one of them, run the command again, adding the proper `--index` (or `-i` to make it shorter) argument.

## Syntax

    tst checkout [<id>|<name>] [--index|-i <index>]