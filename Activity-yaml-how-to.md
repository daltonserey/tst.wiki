The activity `yaml` file is a user friendly file to specify an activity. It allows the user to describe most metadata of activities, including the text itself as well as the activity io tests.

## Edit and commit

Whenever you edit the activity yaml, it must be committed to be saved to the server. The activity yaml will be checked for minimal structure and consistency. Thus, don't be afraid to commit often. Remember, however, that tst is not a version control system for activities. Only tests are effectively version controlled.

## Properties

### `name`

The lower case and POSIX compliant name of the activity. Use only lower case letters, digits and `-`, `_`, and `.`. The first char must be a letter or digit. This property is mandatory.

### `label`

The short, screen name of the activity. This label is used in listings and whenever a human readable name is required. This is a unicode string. However, be aware that being correctly printed in your screen also depends on the configuration of your terminal and/or browser. This property is mandatory.

### `type`

The type of the activity. This is deprecated. Soon it will be removed. Valid values are: `lesson`, `problem` or `quiz`. This property is non mandatory (default value is `problem`).

### `text`

Either a file name or the markdown text itself. If the value is a single line string (it contains no `\n`) it is considered the name of the file that contains the markdown text. Otherwise, it is expected to be a multiline string that represents the markdown text itself. This property is mandatory.

### `tests`

Either a file name or a map containing the specification of the tests. If the value type is a map it is considered to be the specification itself. If it is a single line string it is considered the name of a yaml file that contains the test specification. This property is not mandatory.