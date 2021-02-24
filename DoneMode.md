# Finished Task Management Mode - `done` Mode

The Finished Task Management Mode (or `done` mode) can be accessed by specifying `done` as the first parameter to `tx`:

```
$ tx done
```

All options below are *actions* - operations on tasks that can be passed multiple times and in any order to modify the finished tasklist.

Unlike `tasks` mode, you cannot add a task directly to the finished tasklist. Use `-f`/`--finish` from Active Task Management.

## *No actions*

Specifying 0 actions will list the finished tasklist:

```
$ tx done
1 - One finished
2 - Two finished
```

## `-r`/`--restore`

Using `--restore`, you can move tasks from the finished tasklist back to the active tasklist.

### Example

```
$ tx done
1 - One finished
2 - Two finished

$ tx done -r 1
1 - Two finished

$ tx done --restore=l

```

## `-a`/`--restore-all`

`--restore-all` is convenience action that restores all finished tasks, equivalent to `--restore f-l`.

### Example

```
$ tx done
1 - One finished
2 - Two finished

$ tx done -a

```

## `-d`/`--delete`

This action removes finished tasks permanently from the finished tasklist.

### Example
```
$ tx done
1 - One finished
2 - Two finished
3 - Three finished

$ tx done -d 2,3
1 - One finished

$ tx done --delete=f

```

## `-w`/`--wipe`

Using this action will remove all finished tasks from the finished tasklist. You can also use `--delete f-l`, but `-w` is more convenient.

### Example
```
$ tx done
1 - One finished
2 - Two finished
3 - Three finished

$ tx done -w

```