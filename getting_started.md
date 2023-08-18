## Getting Started

### Installation

System Requirements:

- macOS >=13, Linux
- Python >= 3.7
- make >= 4.3 (manual installation required)

#### Automatic Installation

Recommend using pip to install `kuki`.

```bash
pip install kuki
```

#### Manual Installation(For development)

Clone the repo, install dependencies and `kuki`

```
git clone https://github.com/jshinonome/kuki.git

cd kuki

pip install -r requirements.txt

make install
```

### Publish First Package

1. make a package directory

```
mkdir first-package
cd first-package
```

2. initialize kuki package, input package name, description, author, git repo url and package type

```
kuki --init

package name: (first-package)
description: my first package
author: Saitama
git repository: https://github.com/saitama/first-package
package type: (q)
2023-07-20 23:19:08 INFO: About to write to kuki.json
2023-07-20 23:19:08 INFO:
{
  "name": "first-package",
  "version": "0.0.1",
  "description": "my first package",
  "author": "Saitama",
  "git": "https://github.com/saitama/first-package",
  "type": "q",
  "dependencies": {}
}
Is this OK? (YES/no)
```

3. the following files and directory are automatically generated

```
tree
.
├── kuki.json
├── README.md
└── src

```

4. create a source file in `src` directory

```bash
cat > src/util.q
.firstPackage:"hello kuki!";
```

5. create an account for publishing package from the sign up web page, and verify your email address

```
kuki --adduser

2023-08-14 10:04:19 INFO: Create your account at:
2023-08-14 10:04:19 INFO: https://kuki.auth.ap-southeast-2.amazoncognito.com/signup?client_id=6r51ebpp6o14ecqsv8mvn2o160&response_type=code&scope=aws.cognito.signin.user.admin&redirect_uri=https%3A%2F%2Fkuki.ninja
Press ENTER to open in the browser
```

5. publish first-package

```
kuki --publish
```

#### Typical Package Structure

```
.
├── kuki_index.json - updated by "kuki [install|uninstall]"
├── kuki.json       - initialized by "kuki init"
├── README.md       - initialized by "kuki init"
├── cfg             - configuration directory
├── src             - source code directory
└── test            - test code directory
```

#### Default Publish Glob Patterns

- `kuki.json`
- `README.md`
- `cfg/*`
- `src/*`

use `.kukiinclude` to specified extra patterns for publishing

### Install Dependency Package

1. go to first-package directory, and install `lodash`

```bash
kuki --install lodash
```

2. confirm that `lodash` shows up in `dependencies` of `kuki.json`

3. import `lodash`, create `main.q` in src folder

```q
import {"lodash/lodash.q"};
```

:warning: about `import`

- `import` is only loaded when starting the process with `ktrl`
- path starts with `./` or `../` is relatively from the file
- path starts with alphabet is from `$HOME/kuki` or `$KUKIPATH`

### Create Test File

1. go to first-package directory and create a test file, `main.test.q`

```q
.kest.Test["is Saturday";{
  0=mod[.z.D;7]
 }];

```

2. run the test with `kest`, refer to [kest](./kest.md) for all features.

```bash
kest
```

:warning: if the binary name is different from `q`, run `kest -init` to initialize a `kest.json` to configure binary name etc.

### Start DEV Process

1. go to first-package directory, create a local profile, refer to [ktrl](./ktrl.md) for details

```bash
ktrl --config --profile q4.0
```

```
binary (q):
binaryHome ():
binaryType (q):
envPath ():
licenseDir ():
2023-07-22 13:58:42 INFO: About to write to ktrl/profile/q4.0.profile.json
2023-07-22 13:58:42 INFO:
{
  "envPath": "",
  "binary": "q",
  "binaryType": "q",
  "binaryHome": "",
  "licenseDir": ""
}
Is this OK? (YES/no)
```

2. create a local process, no need src for the `file`

```bash
ktrl --config --profile main
```

```
args ([]):
dbPath ():
file (): main.q
2023-07-22 14:32:27 INFO: About to write to ktrl/process/main.process.json
2023-07-22 14:32:27 INFO:
{
  "file": "lodash.q",
  "dbPath": "",
  "args": []
}
Is this OK? (YES/no)
```

:notebook: local process configuration doesn't require `package` and `version`

3. start an instance using created profile and process configurations

```bash
ktrl --start --profile q4.0 --process main
```

### Start PROD Process

1. from **any** folder, install a package in global mode

```bash
kuki --global --install lodash
```

2. create a global profile

```bash
ktrl --global --config --profile q4.0
```

```
binary (q):
binaryHome ():
binaryType (q):
envPath ():
licenseDir ():
2023-07-22 14:43:36 INFO: About to write to /home/jshinonome/kuki/_profile/q4.0.profile.json
2023-07-22 14:43:36 INFO:
{
  "envPath": "",
  "binary": "q",
  "binaryType": "q",
  "binaryHome": "",
  "licenseDir": ""
}
Is this OK? (YES/no)
```

3. create a global process

```bash
ktrl --global --config --process lodash
```

```
args ([]): -g 1 -q
dbPath ():
file (): lodash.q
package (): lodash
version (): 0.0.2
2023-07-22 14:51:53 INFO: About to write to /home/jshinonome/kuki/_process/lodash.process.json
2023-07-22 14:51:53 INFO:
{
  "package": "lodash",
  "version": "0.0.2",
  "file": "lodash.q",
  "dbPath": "",
  "args": [
    "-g",
    "1",
    "-q"
  ]
}
Is this OK? (YES/no)
```

4. start the process

```bash
ktrl --start --global --profile q4.0 --process lodash
```
