# Command: `new`

Creates an activity, a group or an event in the current directory. Observe that this command does not send any data to the server. After the new activity is properly edited, the [[commit command|commit]] must be used to save the new activity to the server.

## Syntax
The general syntax is:
```
tst new <type> <activity_name>
```

Where `type` is one of `activity`, `group` or `event`.

---
**Observation** The current implementation accepts only the `activity` type.