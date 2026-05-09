## ktrl

K conTRoL CLI

### Process Variables

- `.ktrl.process.HostAlias` - hostname alias, defined in profile.json
- `.ktrl.process.Name` - name of process.json
- `.ktrl.process.Instance` - instance number, as same as port number

### Configuration

#### Types

- [name].profile.json
  - envPath: environment file to be sourced before starting the process
  - binary: full path or short cut
  - binaryType: q, k, k9
  - binaryHome: QHOME path for q
  - licenseDir: QLIC for q
  - hostAlias: hostname alias, loaded as `.ktrl.process.HostAlias`
- [name].process.json
  - package: name
  - version: version
  - file: entry file
  - dbPath: hdb path to be loaded before loading the entry file
  - args: arguments for the process

#### Profile Locations

- :construction: mongodb: stored in MongoDB
- global: `[KUKIPATH]/_profile`
- workspace: `[WORKSPACE]/ktrl/profile`

#### Process Locations

- :construction: mongodb: stored in MongoDB
- global: `[KUKIPATH]/_process`
- workspace: `[WORKSPACE]/ktrl/process`

:notebook: In local mode, if a profile is not found in the workspace, ktrl falls back to the global profile directory.

### Command Options

#### config

Create or update a profile `profile_name.profile.json`

`ktrl -c [--global] --profile profile_name`

Create or update a process `process_name.process.json`

`ktrl -c [--global] --process process_name`

#### list

list profiles

`ktrl -l [--global] profile`

list processes

`ktrl -l [--global] process`

#### start

start an instance uses specified profile name and specified process name

`ktrl -s [--global] --profile profile_name --process process_name`

#### --debug

start in debug mode

`ktrl -s --profile profile_name --process process_name --debug`

#### --kargs

overwrite process arguments

`ktrl -s --profile profile_name --process process_name --kargs "-q -g 1"`

#### --label

internal usage, attached to process with a prefix `ktrl-`

`ktrl -s --profile profile_name --process process_name --label my_label`

### Default

#### Profile

```json
{
  "envPath": "",
  "binary": "q",
  "binaryType": "q",
  "binaryHome": "",
  "licenseDir": "",
  "hostAlias": ""
}
```

#### Process

```json
{
  "package": "",
  "version": "",
  "file": "",
  "dbPath": "",
  "args": [],
  "console_size": [25, 80],
  "error_traps": "none",
  "garbage_collection": "deferred",
  "memory_limit": 0,
  "offset_time": 0,
  "port": "0W",
  "precision": 7,
  "quiet": false,
  "threads": 0,
  "timeout": 0,
  "timer_period": 0,
  "disable_system_cmd": 0,
  "replicate": "",
  "tls": "plain",
  "blocked": false
}
```
