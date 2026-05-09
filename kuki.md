## kuki

K Ultimate pacKage Installer

### Environment Configuration

#### Global

- default kuki path `$HOME/kuki`, use environment variable `KUKIPATH` to overwrite the path
  - `_config/kukirc.json`: target registry site and token configuration
  - `_cache`: directory caches downloaded package files
  - `_profile`: directory for q/k process profile
  - `.index`: index for installed packages
- use environment variable `KUKIREGISTRY` to set the default registry URL

#### Package

- `kuki.json`: package information and dependencies

  ```json
  {
    "name": "my-package",
    "version": "0.0.1",
    "description": "",
    "author": "",
    "repository": {
      "type": "git",
      "url": ""
    },
    "type": "q",
    "dependencies": {},
    "publishConfig": {
      "registry": ""
    }
  }
  ```

  - `name`: only allows lower cases(a-z) and hyphen(-), optionally scoped with `@scope/`
  - `type`: `q`, `k`, or `k9`
  - `publishConfig.registry`: optional, overrides the default registry for publishing

- `kuki_index.json`: maintains indices of all required packages. For a version conflict:
  - it will use specified version if it is a direct dependency
  - latest version if it is not a direct dependency
- `.kukiinclude`: extra glob pattern for publishing

#### Default Publish Glob Patterns

- `kuki.json`
- `kuki_index.json`
- `README.md`
- `cfg/*`
- `src/*`

use `.kukiinclude` to specify extra patterns for publishing

### Command Options

#### help

print command options help of `kuki`

```bash
kuki -h
# or
kuki --help
```

#### login

login to the registry

```bash
kuki --login
# login with scope and registry
kuki --login --scope=@myScope/ --registry=https://npm.pkg.github.com
```

#### config

use format 'field=value', supports registry and token only

```bash
kuki -c registry=https://localhost token=some_token
# or
kuki --config registry=https://localhost token=some_token
# use --scope for scoped configuration
kuki -c registry=https://npm.pkg.github.com --scope=@myScope/
```

#### init

init kuki.json for a new package

```bash
kuki --init
```

#### pack

pack source codes into a `tgz` file

```bash
kuki --pack
```

#### publish

publish current package to the registry

```bash
kuki -p
# or
kuki --publish
```

#### unpublish

unpublish all versions or a version of a package from the registry

```bash
# unpublish all versions of dummy
kuki --unpublish dummy
# unpublish a version of dummy
kuki --unpublish dummy@0.0.1
```

#### download

download a package from the registry

```bash
kuki -d dummy
# or
kuki --download dummy@0.0.1
```

#### install

install packages to the local repo, supports multiple packages

```bash
# install a single package
kuki -i dummy
# install a specific version
kuki --install dummy@0.0.1
# install multiple packages
kuki -i dummy lodash
# install all missing dependencies from kuki.json
kuki -i
# install from a local tarball
kuki -i ./dummy-0.0.1.tgz
# force reinstall
kuki -i dummy --force
```

install all dependencies based on kuki.json file in current folder

```bash
kuki -i
# or
kuki --install
```

#### global

global mode, work with install

```bash
kuki -g -i dummy
# or
kuki --global --install dummy@0.0.1
```

#### force

force to install packages, work with `install`

```bash
kuki --force --install dummy@0.0.1
# or
kuki --force --install
# or
kuki --global --force --install dummy@0.0.1
```

#### uninstall

uninstall packages from current working package, supports multiple packages

```bash
kuki -u dummy
# or
kuki --uninstall dummy
# uninstall multiple packages
kuki -u dummy lodash
```

#### version

roll up version in the `kuki.json`

```bash
kuki -v patch
# or
kuki --version minor
# or
kuki --version major
```

#### search

search package on the registry

```bash
kuki -s dummy
# or
kuki --search dummy
```

#### -q

print q framework source folder

```bash
kuki -q
```

#### --insecure

disable TLS certificate verification for HTTP requests, works with any command

```bash
kuki -i dummy --insecure
kuki --publish --insecure
```

#### --scope

configure for scoped packages, works with config, login, and search

```bash
kuki --login --scope=@myScope/ --registry=https://npm.pkg.github.com
kuki -c registry=https://registry.example.com --scope=@myScope/
```
