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
- [name].process.json
  - package: name
  - version: version
  - file: entry file
  - dbPath: hdb path to be loaded before loading the entry file
  - args: arguments for the process

#### Profile Locations

- :construction: mongodb: stored in MongoDB
- global: `[KUKIPATH]/_profile`
- workspace: `[WORKSPACE]/profile`

#### Process Locations

- :construction: mongodb: stored in MongoDB
- global: `[KUKIPATH]/_process`
- workspace: `[WORKSPACE]/process`

### Command Options

#### config

Create or update a profile `profile_name.profile.json`

`ktrl --config [--global] --profile profile_name`

Create or update a process `process_name.process.json`

`ktrl --config [--global] --process process_name`

#### list

list profiles

`ktrl --list [--global] profile`

list processes

`ktrl --list [--global] process`

#### start

start an instance uses specified profile name and specified process name

`ktrl --start [--global] [--debug] --profile profile_name --process process_name`

### Default

#### Profile

```
{
  "envPath": "",
  "binary": "q",
  "binaryType": "q",
  "binaryHome": "",
  "licenseDir": "",
}
```

#### Process

```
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
  "port": 31800,
  "precision": 7,
  "quiet": False,
  "threads": 0,
  "timeout": 0,
  "timer_period": 0,
  "disable_system_cmd": 0,
  "replicate": "",
  "tls": "plain",
  "blocked": False,
}
```
