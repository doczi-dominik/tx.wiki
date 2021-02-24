# Configuration Options

Configurations options are options which are understood and used by all modes of `tx`. One would generally set these options in a shell alias and forget about them.

## `-L`/`--list`

Use this option to provide the path to the taskfile you want to manage. If unspecified, `tx` will use the path `./tasks`. **Only supply a regular taskfile's path**, the paths of other taskfiles *(like a finished tasklist or a sync information file)* will be derived from the regular path.

### Examples

```sh
$ tx -L tasks.txt tasks
```

```sh
$ tx --list=tasks.txt done  # Managing the finished tasklist, but the regular tasklist path is passed.
```

```sh
$ tx -L ~/tasklists/todo sync
```

```sh
$ tx tasks  # Same as tx --list=tasks tasks
```

## `-D`/`--delete-if-empty`

If this flag is passed, when saving an empty taskfile, it will be deleted instead. Use this if you want to keep your working directory clean when using a non-hidden file as a taskfile. Please note that `--delete-if-empty` has no effect on backup tasklists.

## `-C`/`--callback`

Using this option, you can specify a shell command or shell script that will run after a successful save operation. The output of the command is shown.

### Examples

```sh
$ tx -C "echo Saved!" tasks
```

```sh
$ tx --callback=".scripts/tx_callback.sh" tasks
```

## `-O`/`--offline`

If this flag is present, `tx` will disregard Syncing entirely and will default to loading a local tasklist. Since loading a tasklist from a Sync service might be slow, use this to quickly preview a tasklist.

## `-R`/`--reckless`

Use this flag to disable the creation of backup taskfiles after every save operation.

## `-Q`/`--quiet`

If this flag is passed, `tx` will not print warning messages like:

```
W: Local tasklist is newer than the synced one. Uploading local tasklist.
```

## `-U`/`--fallback-sync-url`

This option specifies the Sync URL to use when a tasklist has no explicitely configured option. By default, the fallback Sync URL points to [JSON Blob](https://jsonblob.com/api/jsonBlob/).

### Examples

```sh
$ tx -U "https://172.16.0.1:25565" sync now
```

```sh
$ tx --fallback-sync-url="https://mysyncurl.com/" sync now
```