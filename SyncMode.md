# Syncfile Management Mode - `sync` Mode

`sync` mode is used for all operations concerning syncing and editing a syncfile. Unlike other modes, `sync` mode does not use *actions*, but *subcommands*.

## `enable`

Using the `enable` subcommand, you can enable syncing for a tasklist.

### <a id="enasync">`syncID`</a>

The `enable` subcommand has a positional argument for specifying an already existing Sync ID. If this field is empty, a Sync ID will be requested from the Sync service.

### `-u`/`--sync-url`

The `--sync-url` flag on `enable` is used to specify a custom Sync service. The Sync ID will be requested from the specified Sync service and that service will be paired with the tasklist.

### Examples

```sh
$ tx sync enable
"fe80-asdfa-asdfa-asdfa" from "https://jsonblob.com/api/jsonBlob"

$ tx --list=anotherList.txt sync enable customID
"customID" from "https://jsonblob.com/api/jsonBlob"

$ tx sync enable -u "http://privateService.eu"
"privateID1" from "http://privateService.eu"
```

## `disable`

The `disable` subcommands disables Syncing for a tasklist. Please note that the Sync ID can be reused, as `disable` does not delete the tasklist from the Sync service. *(However, JSON Blob deletes blobs after 150 days of inactivity)*

## `free`

`free` disables Syncing for a tasklist just like `disable` does, but it "frees" the Sync service from a tasklist by requesting deletion from the service, too.

### <a id="freesync">`syncID`</a>

The first positional argument for `free` can be used to specify another Sync ID to be deleted from the service.

### Examples

```sh
$ tx sync free
$ tx sync free privateID1
```

## `now`

Use the `now` subcommand to upload the current local tasklist to the Sync service. This bypasses all "is outdated?" checks and will overwrite the synced tasklist.

## `switch`

The `switch` subcommand can be used to switch Sync services for a tasklist. It is equivalent to running `tx sync free` and `tx sync enable --sync-url` in this order.

### Examples
```sh
$ tx sync switch https://newService.com
"requestedID" from "https://newService.com"

$ tx sync switch https://newService.com existingID
"existingID" from "https://newService.com"

$ tx sync switch
"requestedID" from "https://fallback-sync-service.com"
```