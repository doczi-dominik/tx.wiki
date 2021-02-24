# Output Options

Output Options are options which influence how `tx` prints to `STDOUT`. Like Configuration Options, these are understood globally by all modes of `tx` and should be set in an alias or similar.

## `-o`/`--format`

By using this option, you can specify how a task looks when printed by `tx` using placeholders. The following placeholder values can be used:
    - `{index}`: A task's index in its tasklist.
    - `{task}`: A task's text field.
    - `{creationDate}`: The date the task was created in `YYYY/mm/dd` format.
    - `{creationTime}`: The time the task was created in `HH:MM` format.
    - `{finishedDate}`: The date the task was last marked as finished in `YYYY/mm/dd` format.
    - `{finishedTime}`: The time the task was last marked as finished in `HH:MM` format.

To use these "reserved" words in the output, simply double the braces.

### Examples

```sh
# Default
$ tx -o "{index} - {task}" tasks
1 - Hello
2 - World
```

```sh
# With Creation Info
$ tx --format="{index} - {task} ({creationDate}/{creationTime})" done
1 - Finished one (2003/03/21/14:35)
2 - Finished two (2003/03/22/08:06)
```

```sh
# With literal placeholders
$ tx -o="{{index}}: {index} - {{task}}: {task}" tasks
{index}: 1 - {task}: Hello
{index}: 2 - {task}: World
```