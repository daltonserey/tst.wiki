# Command: `commit`

The `commit` command allows a user to send his current answer to an assignment to the server. The command will send a copy of the file indicated in the command line to the server.

In the current implementation, tst also requests the server to send the last committed answer to verification. This behavior, however, will be soon modified. In order to request the server to verify the answer, the user will be required to use the [[verify]] command.