# Selectors

Selectors provide a quick and versatile way of selecting specific tasks from a tasklist. Selectors are used in various actions in both active and finished task management modes.

Tasks are paired with an **index** starting from 1 in the order that they are loaded. These indexes are fixed to their tasks until all operations complete. This means that you do not have to worry about "leaving gaps" when executing multiple actions.

### Example

Using the tasklist:
```
1 - one
2 - two
3 - three
4 - four
5 - five
```

...with the command:
```sh
$ tx tasks --remove 2 --finish 4
```

... gets executed this way:

1. Execute `--remove 2`
    - Before:
    ```
    1 - one
    2 - two
    3 - three
    4 - four
    5 - five
    ```
    - After:
     ```
    1 - one
    3 - three
    4 - four
    5 - five
    ```
2. Execute `--finish 4,1`
    - Before:
    ```
    1 - one
    3 - three
    4 - four
    5 - five
    ```
    - After:
     ```
    3 - three
    5 - five
    ```
3. No actions remain - calculate new indexes, then print and save
    - Before:
    ```
    3 - three
    5 - five
    ```
    - After:
     ```
    1 - three
    2 - five
    ```

Another strong suit of selectors are the use of multiple formats and placeholders.

## Index Format

The index format is the simplest one, because it is just an index *(like in the example above)*.
The index format can only select one task.

### Examples
```
1
5
8
```

## CSV Format

Using the CSV (Comma-Separated Values) format, you can select multiple tasks by separating their indexes with commas. Whitespaces will be ignored *(although wrinting whitespaces in a shell is more trouble that it's worth)*.

### Examples
```
1,2,3
2, 4, 8
3, 9,2
```

## Range Format

The range format can select all tasks between two indexes. The range format will "cross gaps" between indexes, too. Whitespaces can be used here, too, but is not recommended.

### Examples
```sh
1-3
5-2  # Note: tx will flip the values, but a warning will be issued
2 - 9
```

## Placeholders

Instead of writing digits for indexes, writing the letter `r` or `f` always refers to the first task in a tasklist, and `l` always refers to the last one. The letter `r` is included to enable a fast way of removing the first task: `tx tasks -rr`, just like finishing does with: `tx tasks -ff`.

These placeholders are case-insensitive and can be used with **all formats**.

### Examples
```sh
R  # First task
f-l  # Range notation for all tasks
F,3,L  # CSV notation for the first task, the task with index 3 and the last task
```