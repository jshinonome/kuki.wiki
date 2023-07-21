## Getting Started

### Installation

System Requirements:

- macOS, Linux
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

### Package Structure

```
.
├── kuki_index.json - updated by "kuki [install|uninstall]"
├── kuki.json       - initialized by "kuki init"
├── README.md       - initialized by "kuki init"
├── cfg             - configuration directory
├── src             - source code directory
└── test            - test code directory
```

### Default Publish Glob Patterns

- `kuki.json`
- `README.md`
- `cfg/*`
- `src/*`

use `.kukiinclude` to specified extra patterns for publishing

### Publish First Package

1. make a package directory

```
mkdir first-package
cd first-package
```

2. initialize kuki package, input package name, description, author and git repo url

```
kuki --init

package name: (first-package)
description: my first package
author: Saitama
git repository: https://github.com/saitama/first-package
2023-07-20 23:19:08 INFO: About to write to kuki.json
2023-07-20 23:19:08 INFO:
{
  "name": "first-package",
  "version": "0.0.1",
  "description": "my first package",
  "author": "Saitama",
  "git": "https://github.com/saitama/first-package",
  "dependencies": {}
}
Is this OK? (YES/no)

# the following files and directory will be added
tree
.
├── kuki.json
├── README.md
└── src

```

3. create a source file in `src` directory

```bash
cat > src/util.q
.firstPackage:"hello kuki!";
```

4. create an account for publishing package

```
kuki --adduser

Username: Saitama
Password:
Confirm password:
Email: saitama@gmail.com
2023-07-20 23:24:56 INFO: About to register 'Saitama' with 'some'
Is this OK? (yes/no) yes
```

5. publish first-package

```
kuki --publish
```
