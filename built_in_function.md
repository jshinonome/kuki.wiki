## import

use **curly brackets {}** for importing packages or source code relatively

### Relative Import

Only works in source code file. It doesn't work interactively, as it doesn't know which file imports runs. (vscode plugin may be updated support import source code from relative directory)

```q
import {"./util.q"};
import {"../lib/calc.q"};
```

### Absolute Import

```q
import {"lodash/lo.q"};
```

## ktrl

k control utilities library

| function                | arg                                                                      | return type       | description                                 |
| ----------------------- | ------------------------------------------------------------------------ | ----------------- | ------------------------------------------- |
| `.ktrl.Spawn`           | profile: sym<br>process: sym<br>isDetached: boolean<br>isGlobal: boolean | label as sym      | spawn a ktrl process                        |
| `.ktrl.Wait`            | profile: sym<br>process: sym<br>isGlobal: boolean                        | exit code as long | spawn and wait til a ktrl process finishing |
| `.ktrl.MakeNohupLogDir` | path: sym\|null                                                          | null              | make a directory for nohup logs             |
| `.ktrl.Kill`            | label: sym                                                               | null              | kill a process by label                     |
| `.ktrl.ForceKill`       | label: sym                                                               | null              | force to kill a process by label            |
| `.ktrl.KillAttached`    |                                                                          | null              | kill all attached processes                 |
| `.ktrl.Interrupt`       | label: sym                                                               | null              | interrupt a process by label                |
| `.ktrl.IsRunning`       | label: sym                                                               | boolean           | check if a process is running by label      |
| `.ktrl.GetPid`          | label: sym                                                               | long              | get pid by label                            |
| `.ktrl.GetPort`         | label: sym                                                               | long              | get port by label                           |
| `.ktrl.ListInstances`   |                                                                          | table             | list all instances                          |

## cli

Command line options library

> options start with k and follows an upper letter, e.g. kOption, are reserved and ignored

| function          | arg                                                            | return type | description                     |
| ----------------- | -------------------------------------------------------------- | ----------- | ------------------------------- |
| `.cli.SetName`    | string                                                         |             | command line name, for help     |
| `.cli.Parse`      | skipHelp: boolean (optional)                                   | dict        | parse options                   |
| `.cli.Args`       |                                                                | dict        | last parsed argument dictionary |
| `.cli.Selection`  | name: sym<br>selections: any list<br>description: string       |             | selection type arg option       |
| `.cli.String`     | name: sym<br>defaultValue: char\|string<br>description: string |             | string type arg option          |
| `.cli.Boolean`    | name: sym<br>defaultValue: bool<br>description: string         |             | bool type arg option            |
| `.cli.Float`      | name: sym<br>defaultValue: float<br>description: string        |             | float type arg option           |
| `.cli.Long`       | name: sym<br>defaultValue: long<br>description: string         |             | long type arg option            |
| `.cli.Int`        | name: sym<br>defaultValue: int<br>description: string          |             | int type arg option             |
| `.cli.Date`       | name: sym<br>defaultValue: date<br>description: string         |             | date type arg option            |
| `.cli.Datetime`   | name: sym<br>defaultValue: datetime<br>description: string     |             | datetime type arg option        |
| `.cli.Minute`     | name: sym<br>defaultValue: minute<br>description: string       |             | minute type arg option          |
| `.cli.Second`     | name: sym<br>defaultValue: second<br>description: string       |             | second type arg option          |
| `.cli.Time`       | name: sym<br>defaultValue: time<br>description: string         |             | time type arg option            |
| `.cli.Timestamp`  | name: sym<br>defaultValue: timestamp<br>description: string    |             | timestamp type arg option       |
| `.cli.Symbol`     | name: sym<br>defaultValue: sym<br>description: string          |             | sym type arg option             |
| `.cli.Booleans`   | name: sym<br>defaultValue: bools<br>description: string        |             | bools type arg option           |
| `.cli.Floats`     | name: sym<br>defaultValue: floats<br>description: string       |             | floats type arg option          |
| `.cli.Longs`      | name: sym<br>defaultValue: longs<br>description: string        |             | longs type arg option           |
| `.cli.Ints`       | name: sym<br>defaultValue: ints<br>description: string         |             | ints type arg option            |
| `.cli.Dates`      | name: sym<br>defaultValue: dates<br>description: string        |             | dates type arg option           |
| `.cli.Datetimes`  | name: sym<br>defaultValue: datetimes<br>description: string    |             | datetimes type arg option       |
| `.cli.Minutes`    | name: sym<br>defaultValue: minutes<br>description: string      |             | minutes type arg option         |
| `.cli.Seconds`    | name: sym<br>defaultValue: seconds<br>description: string      |             | seconds type arg option         |
| `.cli.Times`      | name: sym<br>defaultValue: times<br>description: string        |             | times type arg option           |
| `.cli.Timestamps` | name: sym<br>defaultValue: timestamps<br>description: string   |             | timestamps type arg option      |
| `.cli.Symbols`    | name: sym<br>defaultValue: syms<br>description: string         |             | syms type arg option            |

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

| function                | arg                                          | return type | description                         |
| ----------------------- | -------------------------------------------- | ----------- | ----------------------------------- |
| `.path.ToHsym`          | path: string\|sym                            | sym path    |                                     |
| `.path.ToString`        | path: string\|sym                            | string      |                                     |
| `.path.IsDir`           | path: string\|sym                            | boolean     |                                     |
| `.path.MkDir`           | path: string\|sym                            | null        |                                     |
| `.path.IsFile`          | path: string\|sym                            | boolean     |                                     |
| `.path.Exists`          | path: string\|sym                            | boolean     |                                     |
| `.path.Remove`          | path: string\|sym                            | boolean     | support removing file only          |
| `.path.Walk`            | path: string\|sym                            | table       |                                     |
| `.path.Glob`            | path: string\|sym<br>pattern: string         | table       | support q pattern only              |
| `.path.Home`            |                                              | sym path    |                                     |
| `.path.Cwd`             |                                              | sym path    |                                     |
| `.path.GetRealPath`     | path: string\|sym                            | sym path    | use Linux command `realpath`        |
| `.path.JoinPath`        | path: string\|sym<br>subPaths: strings\|syms | sym path    |                                     |
| `.path.GetRelativePath` | pathFunc: function                           | sym path    | pathFunc format `{"relative/path"}` |

## kuki

Kuki utility library

| function        | arg          | description              |
| --------------- | ------------ | ------------------------ |
| `.kuki.SetPath` | path: string | set the import base path |

## timer

Timer Library

| function                             | arg                                                                                                                             | return type               | description                |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------- | -------------------------- |
| `.timer.SetInterval`                 | ms: millisecond                                                                                                                 |                           | set timer interval         |
| `.timer.Milliseconds`                |                                                                                                                                 | 1 millisecond as timespan |                            |
| `.timer.Second`                      |                                                                                                                                 | 1 second as timespan      |                            |
| `.timer.Minute`                      |                                                                                                                                 | 1 minute as timespan      |                            |
| `.timer.Hour`                        |                                                                                                                                 | 1 hour as timespan        |                            |
| `.timer.Day`                         |                                                                                                                                 | 1 day as timespan         |                            |
| `.timer.AddJob`                      | functionCall: general list or string<br>startTime: timestamp<br>endTime: timestamp<br>interval: timespan<br>description: string |                           | add a job                  |
| `.timer.AddJobAtTime`                | functionCall: general list or string<br>startTime: timestamp<br>description: string                                             |                           | add a job at time          |
| `.timer.AddJobAfter`                 | functionCall: general list or string<br>interval: timespan<br>description: string                                               |                           | add a job after interval   |
| `.timer.GetJobs`                     |                                                                                                                                 | jobs as a table           | get all jobs               |
| `.timer.GetJobsByDescription`        | pattern: string                                                                                                                 | jobs as a table           | get jobs by pattern        |
| `.timer.ActivateJobs`                | jobId: long                                                                                                                     |                           | activate jobs by id        |
| `.timer.DeactivateJobs`              | jobId: long                                                                                                                     |                           | deactivate jobs by id      |
| `.timer.ActivateJobsByDescription`   | pattern: string                                                                                                                 |                           | activate jobs by pattern   |
| `.timer.DeactivateJobsByDescription` | pattern: string                                                                                                                 |                           | deactivate jobs by pattern |
| `.timer.Start`                       |                                                                                                                                 |                           | start timer                |
| `.timer.Stop`                        |                                                                                                                                 |                           | stop timer                 |
| `.timer.Clear`                       |                                                                                                                                 |                           | clear deactivate jobs      |
