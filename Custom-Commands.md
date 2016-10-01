Custom commands provide additional functionality to tst. It is an appropriate way to experiment with new commands before they are definitely added to the code base. Or to add really customised functionality to some specific use or environment.

## Internal vs External Commands

An internal command is a function invoked from within the running process of the `tst` main script. An external command, on the other hand is a completely independent script that is invoked by `tst` in a separate process. Internal commands are usually faster to run than external processes, but are limited to be written in python as a function. External commands can be written in any programming language (limited only by the environment in which they will run). Both can have access to `tst` services and facilities, so they can be easily integrated to the rest of the suite. 

## Internal commands

To write an internal command write a python