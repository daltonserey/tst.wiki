> IMPORTANT. Remember that during the experimental phase, the `checkout` command is named `checkout2` to avoid problems with the original `checkout` command. In the near future, the two commands will be merged. See the documentation of the [[new checkout]].

The `checkout` command allows a user to download all files of an assignment or activity. The command requires a single argument, the identification of the assignment or activity. A pattern can also be provided. In this case, tst will search for objects that belong to (or are shared with) the user that match the pattern. If more than one name matches the server responds with a list of alternatives. If a single name matches, the server responds with the proper object.

## Syntax

    tst checkout [<id>|<pattern>]