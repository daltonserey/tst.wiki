Removes files from the activity. Observe that this command does not remove the files from the file system. It only removes them from the activity. If the file existed in the activity in the last commit this change will be indicated by the [[status]] command. The command will fail if any of the files is not listed within the activity.

## Syntax
```
tst remove filename...
```