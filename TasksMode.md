# Active Tasks Management Mode - `tasks` mode

Active Tasks Management Mode (or `tasks` mode) is invoked by passing `tasks` as the first parameter to `tx`:

```sh
$ tx tasks
```

All options below are *actions* - operations on tasks that can be passed multiple times and in any order to modify the active tasklist.

## *No actions*

To simply list your active tasklist, omit any actions:

```sh
$ tx tasks
1 - These
2 - Are
3 - Active
4 - Tasks
```

To add a new task to the active tasklist, write plaintext as positional arguments. You can also use spaces - `tx` will interpret them correctly:

```sh
# Passing a single string to $2
$ tx task "Another Task"
1 - There
2 - Are
3 - Active
4 - Tasks
5 - Another Task
```

```sh
# Passing multiple strings to $2-$7
$ tx task These Will Be Joined By tx!
1 - There
2 - Are
3 - Active
4 - Tasks
5 - Another Task
6 - These Will Be Joined By tx!
```

## `-a`/`--add`

Use this action to add tasks to the tasklist. This action exists for the off-chance that you want to add a task between two other actions. Since other actions may follow this one, you can only pass a single string otherwise this may happen:

### Example

```sh
$ tx tasks --add one two three four
1 - one  # --add consumed one argument
2 - two three four  # Consumed as positional arguments, joining and adding them.

$ tx tasks -a "one two three four"
1 - one
2 - two three four
3 - one two three four
```

## `-e`/`--edit`

This actions lets you edit an already existing task. The format for `--edit` is special and has two variants:
- Full Edit: `INDEX/NEW` - Replaces the whole text of task at `INDEX` with `NEW`.
- "sed" Edit: `INDEX/OLD/NEW` - Replaces every occurence of `OLD` with `NEW` in the task at `INDEX`.

Please note that you can only use the Index selector format for `--edit` (but placeholders still work!).

### Example

```sh
$ tx tasks
1 - Hello
2 - Buy milk and more milk

$ tx tasks -e f/Howdy
1 - Howdy
2 - Buy milk and more milk

$ tx tasks --edit="2/milk/beer"
1 - Howdy
2 - Buy beer and more beer
```

## `-f`/`--finish`

Use this action to mark tasks as finished, removing it from the active tasklist and moving it into the finished tasklist.

### Example

```sh
$ tx tasks
1 - One
2 - Two
3 - Three
4 - Four
5 - Five

$ tx tasks --finish 2
1 - One
2 - Three
3 - Four
4 - Five

$ tx tasks -f 1,3
1 - Three
2 - Five

$ tx tasks -ff  # "Quick finish" first task
1 - Five
```

## `-r`/`--remove`

This action permanently removes tasks from a tasklist.

### Example

```sh
$ tx tasks
1 - One
2 - Two
3 - Three
4 - Four
5 - Five

$ tx tasks --remove 2
1 - One
2 - Three
3 - Four
4 - Five

$ tx tasks -r 1,3
1 - Three
2 - Five 

$ tx tasks -rr  # "Quick remove" first task
1 - Five
```

## `-w`/`--wipe`

The `--wipe` action removes all tasks from the active tasklist. It is equivalent to `--remove f-l`.

### Example

```sh
$ tx tasks
1 - One
2 - Two
3 - Three
4 - Four
5 - Five

$ tx tasks -w

```

## `-c`/`--complete`

Use this action if you want to mark all active tasks as finished. `--complete` is the same as `--finish f-l`.

### Example

```sh
$ tx tasks
1 - One
2 - Two
3 - Three
4 - Four
5 - Five

$ tx tasks -c

˙˙˙
