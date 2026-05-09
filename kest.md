## kest

K tEST cli

kest finds test files match pattern `*test.q` in `test` folder

### Environment Configuration

`kest.json` test process and environment configuration for the workspace

```json
{
  "process": {
    "console_size": [25, 80],
    "error_traps": "none",
    "garbage_collection": "deferred",
    "memory_limit": 0,
    "offset_time": 0,
    "port": 31800,
    "precision": 7,
    "quiet": false,
    "threads": 0,
    "timeout": 0,
    "timer_period": 0,
    "tls": "plain"
  },
  "profile": {
    "envPath": "",
    "binary": "q",
    "binaryType": "q",
    "binaryHome": "",
    "licenseDir": ""
  }
}
```

### Command Options

:warning: `kest` use single hyphen `-` not double hyphen `--` for command options

#### help

print command options help of `kest`

```
kest -help
```

#### pHelp

print process command options help for process

```
kest -pHelp
```

#### debug

run test in debug mode

```
kest -debug
```

#### init

init kest.json for configuring process

```
kest -init
```

#### testRoot

directory that kest use to search for test files in, default is `test`

```
kest -testRoot testDir
```

#### testOutputFile

write test results to a json file

```
kest -testOutputFile test.json
```

#### testPattern

run only tests with a name that matches the pattern

```
kest -testPattern dummy*
```

#### testFile

run specific test file

```
kest -testFile dummy.test.q
```

### Test Framework

#### Define Test

- `.kest.Test[description;function]`

.e.g make sure the function returns a boolean

```q
.kest.Test["is Saturday";{
  0=mod[.z.D;7]
 }];
```

#### Setup and Teardown

only define one for each test file

- `.kest.BeforeAll function`
- `.kest.AfterAll function`
- `.kest.BeforeEach function`
- `.kest.AfterEach function`

.e.g NO `:` in the following example

```q
.kest.BeforeAll {
  testData::([]sym:10?`1)
 };
```

#### Using Matchers

useful matcher functions, print differences if not match

- `.kest.ToThrow[functionCall;errorMsg]`
- `.kest.ToThrowAs[functionCall;errorPattern]`
- `.kest.Assert[assertion]`
- `.kest.Match[expect;actual]`
- `.kest.MatchPattern[pattern;actual]`
- `.kest.MatchTable[expect;actual]`
- `.kest.MatchDict[expect;actual]`

.e.g

```q
.kest.Test["throw type error";{
  .kest.ToThrow[({x+y};1;`a);"type"]
 }];

.kest.Test["match pattern";{
  .kest.MatchPattern["hello*";"hello kuki!"]
 }];
```
