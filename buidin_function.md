## import

use **curly brackets {}** for importing packages or source code relatively

### Relative Import

Only works in source code file. It doesn't work interactively, as it doesn't know which file imports runs. (vscode plugin may be updated support import source code from relative directory)

```q
import {"./util"};
import {"../lib/calc"};
```

or

```q
import {"./util.q"};
import {"../lib/calc.q"};
```

### Absolute Import

```q
import {"lodash/lo"};
```

or

```q
import {"lodash/lo.q"};
```

## cli

Command line options library

| function          | arg                                                        | return type | description                 |
| ----------------- | ---------------------------------------------------------- | ----------- | --------------------------- |
| `.cli.SetName`    | string                                                     |             | command line name, for help |
| `.cli.Parse`      |                                                            | dict        |                             |
| `.cli.Selection`  | name: sym, selections: any list, description: string       |             | selection type arg option   |
| `.cli.String`     | name: sym, defaultValue: char\|string, description: string |             | string type arg option      |
| `.cli.Boolean`    | name: sym, defaultValue: bool, description: string         |             | bool type arg option        |
| `.cli.Float`      | name: sym, defaultValue: float, description: string        |             | float type arg option       |
| `.cli.Long`       | name: sym, defaultValue: long, description: string         |             | long type arg option        |
| `.cli.Int`        | name: sym, defaultValue: int, description: string          |             | int type arg option         |
| `.cli.Date`       | name: sym, defaultValue: date, description: string         |             | date type arg option        |
| `.cli.Datetime`   | name: sym, defaultValue: datetime, description: string     |             | datetime type arg option    |
| `.cli.Minute`     | name: sym, defaultValue: minute, description: string       |             | minute type arg option      |
| `.cli.Second`     | name: sym, defaultValue: second, description: string       |             | second type arg option      |
| `.cli.Time`       | name: sym, defaultValue: time, description: string         |             | time type arg option        |
| `.cli.Timestamp`  | name: sym, defaultValue: timestamp, description: string    |             | timestamp type arg option   |
| `.cli.Symbol`     | name: sym, defaultValue: sym, description: string          |             | sym type arg option         |
| `.cli.Booleans`   | name: sym, defaultValue: bools, description: string        |             | bools type arg option       |
| `.cli.Floats`     | name: sym, defaultValue: floats, description: string       |             | floats type arg option      |
| `.cli.Longs`      | name: sym, defaultValue: longs, description: string        |             | longs type arg option       |
| `.cli.Ints`       | name: sym, defaultValue: ints, description: string         |             | ints type arg option        |
| `.cli.Dates`      | name: sym, defaultValue: dates, description: string        |             | dates type arg option       |
| `.cli.Datetimes`  | name: sym, defaultValue: datetimes, description: string    |             | datetimes type arg option   |
| `.cli.Minutes`    | name: sym, defaultValue: minutes, description: string      |             | minutes type arg option     |
| `.cli.Seconds`    | name: sym, defaultValue: seconds, description: string      |             | seconds type arg option     |
| `.cli.Times`      | name: sym, defaultValue: times, description: string        |             | times type arg option       |
| `.cli.Timestamps` | name: sym, defaultValue: timestamps, description: string   |             | timestamps type arg option  |
| `.cli.Symbols`    | name: sym, defaultValue: syms, description: string         |             | syms type arg option        |

## log

Log library

| function                   | arg                | description                                   |
| -------------------------- | ------------------ | --------------------------------------------- |
| `.log.Debug`               | msg: any           |                                               |
| `.log.Info`                | msg: any           |                                               |
| `.log.Warning`             | msg: any           |                                               |
| `.log.Error`               | msg: any           |                                               |
| `.log.SetStdLogFile`       | path: sym          |                                               |
| `.log.SetErrLogFile`       | path: sym          |                                               |
| `.log.SetConsoleSize`      | consoleSize: 2 int |                                               |
| `.log.SetDatetimeShortcut` | shortcut: sym      | requires temporal shortcut `` `.z.[TtZzPp] `` |
| `.log.SetLogFormatType`    | formatType: sym    | `` `plain `` or `` `json ``                   |
| `.log.SetJsonHeader`       | header: dict       |                                               |
| `.log.SetLogLevel`         | level: sym         | `` `Debug`Info`Warning`Error ``               |

## path

Path library, sym path starts with `:`

| function                | arg                                        | return type | description                         |
| ----------------------- | ------------------------------------------ | ----------- | ----------------------------------- |
| `.path.ToHsym`          | path: string\|sym                          | sym path    |                                     |
| `.path.ToString`        | path: string\|sym                          | string      |                                     |
| `.path.IsDir`           | path: string\|sym                          | boolean     |                                     |
| `.path.IsFile`          | path: string\|sym                          | boolean     |                                     |
| `.path.Exists`          | path: string\|sym                          | boolean     |                                     |
| `.path.Remove`          | path: string\|sym                          | boolean     | support removing file only          |
| `.path.Walk`            | path: string\|sym                          | table       |                                     |
| `.path.Glob`            | path: string\|sym, pattern: string         | table       | support q pattern only              |
| `.path.Home`            |                                            | sym path    |                                     |
| `.path.Cwd`             |                                            | sym path    |                                     |
| `.path.GetRealPath`     | path: string\|sym                          | sym path    | use Linux command `realpath`        |
| `.path.JoinPath`        | path: string\|sym, subPaths: strings\|syms | sym path    |                                     |
| `.path.GetRelativePath` | pathFunc: function                         | sym path    | pathFunc format `{"relative/path"}` |
