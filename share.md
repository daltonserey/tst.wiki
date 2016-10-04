> This command name and syntax is still being discusses.
 
Adds or removes collaborator users to an activity. This command must be run from within an activity directory. Observe that adding or removing collaborators has immediate effect on the activity saved to the server. Thus, it **requires no commit** to take effect. Furthermore, as this action does not change the activity contents, no version bumping is performed.

## Syntax
To add a collaborator, use:
```bash
tst share add <username>...
```
To remove a collaborator, use:
```bash
tst share remove <username>...
```