## ktrl

K conTRoL CLI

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

`ktrl [--global] --profile profile_name --process process_name`
