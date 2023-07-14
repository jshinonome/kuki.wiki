## ktrl

### Command Options

K conTRoL CLI

### Profile Locations

- :construction: mongodb: stored in MongoDB
- global: `[KUKIPATH]/_profile`
- workspace: `[WORKSPACE]/profile`

#### Init ktrl Profile

init a profile `profile_name.ktrl.json`

`ktrl -init [-global|mongodb] profile_name`

- :construction: with `-mongodb`, ktrl initializes a profile in MongoDB
- with `-global`, ktrl initializes a profile in global profile directory
- without `-global|mongodb`, ktrl initializes a profile in workspace profile directory:

#### Start Process Using ktrl Profile

`ktrl -profile [-global|mongodb] profile_name`

- :construction: with `-mongodb`, ktrl uses a profile in MongoDB
- with `-global`, ktrl uses a profile in global profile directory
- without `-global|mongodb`, ktrl uses a profile as following priorities:
  - workspace profile directory
  - global profile directory
  - MongoDB

#### Config ktrl

`ktrl -config`

Config MongoDB connection details, configuration file path `[KUKIPATH]/_config/ktrlrc.json`
