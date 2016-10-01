Custom commands provide additional functionality to tst. It is an appropriate way to experiment with new commands before they are definitely added to the code base. Or to add really customised functionality to some specific use or environment.

## Internal vs External Commands

In tst there are two types of commands: internal and external. Internal commands are functions invoked from within the running process of the `tst` main script. External commands, on the other hand are scripts on their own that are invoked as separate processes.