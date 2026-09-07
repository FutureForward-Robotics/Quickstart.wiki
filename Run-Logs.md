# Run Logs

Every OpMode records a log while it runs. Afterwards you copy the logs to a computer and chart them.

## Recording

Logging is automatic. `ForwardOpMode` opens a log during init, writes one row per loop, and closes it
on stop.

Some columns appear without being registered:

| Column | Contents |
| --- | --- |
| `loop.hz` | Measured loop rate |
| `loop.inputsMs` | Bulk cache clear and gamepad reads |
| `loop.senseMs` | Every subsystem's `sense()` |
| `loop.schedulerMs` | Button bindings and command bodies |
| `loop.actMs` | Every subsystem's `act()` |
| `<name>.senseMs`, `<name>.actMs` | Per subsystem, named from the class |

The phase columns sum to slightly less than the loop period; the remainder is the log write and the
SDK's own loop. Together they name the mechanism costing loop rate, which is otherwise guesswork.

To record a value, add a line to the subsystem's `logSignals`:

```java
@Override
public void logSignals(RunLog log) {
    log.addSignal("lift.position", () -> position);
    log.addSignal("lift.target", () -> target);
    log.addFlag("lift.atTarget", this::atTarget);
    log.addSlowSignal("lift.amps", () -> motor.getCurrent(CurrentUnit.AMPS), 250);
}
```

| Method | Column contents |
| --- | --- |
| `addSignal(name, DoubleSupplier)` | A number with four decimal places |
| `addFlag(name, BooleanSupplier)` | `1` or `0` |
| `addSlowSignal(name, DoubleSupplier, intervalMs)` | Sampled at most that often, repeated between samples |

Use `addSlowSignal` for values that cost a bus round trip, such as motor current or battery voltage.

Name signals `group.value`. The plotting tool draws one chart per group, taking the group from the
part before the first dot. A name with no dot goes in a group called `misc`.

Signals must be registered before the first row is written. Registering after that throws
`IllegalStateException`. Registering the same name twice throws `IllegalArgumentException`, because
two columns with one name cannot be told apart afterwards.

> **Warning**
> Suppliers run once per loop on the control loop thread. Read a field that `sense()` already stored.
> A supplier that reads hardware adds a bus round trip to every loop.

A supplier that throws leaves its field empty and does not stop the log or the OpMode.

## Events

Signals record values that exist every loop. Events record things that happen at a moment.

```java
log.event("note", "driver took over");
```

Command starts, interrupts, and finishes are recorded automatically by `CommandLogHooks`, so the log
shows which command was running when something went wrong.

## File format

Each run creates a directory under `/sdcard/FIRST/logs/` named `yyyyMMdd-HHmmss-OpModeName`:

```
20260901-115434-TeleOp_Red/
    meta.json
    signals.csv
    events.jsonl
```

`signals.csv` and `events.jsonl` are created when the log opens, so they always exist. `meta.json` is
written at the first logged loop, so a run stopped during init does not have one. Treat it as
optional.

### meta.json

One line:

```json
{"schema":1,"opMode":"TeleOp Red","startedWallClockMs":1788270993559,
 "columns":["t_s","loop","drive.x","drive.y","lift.position"]}
```

`startedWallClockMs` comes from the Robot Controller's clock, which is wrong when it has booted
without a Driver Station. Times within a run are always correct relative to each other.

### signals.csv

The header row is the column list. One row per loop.

```
t_s,loop,drive.x,drive.y,lift.position
0.002,0,12.3457,-0.5000,0.0000
0.022,1,12.4011,-0.4993,14.0000
```

| Column | Contents |
| --- | --- |
| `t_s` | Seconds since the log opened, three decimals, from `System.nanoTime()` |
| `loop` | Loop counter. Gaps mean rows were dropped. |
| others | Four decimals, or `1`/`0` for flags |

An empty field means the supplier threw, returned NaN or infinity, or returned a magnitude too large
to write.

### events.jsonl

One JSON object per line, each with `t` on the same clock as `t_s`, and `type`.

```json
{"t":0.001,"type":"run","event":"start","opMode":"TeleOp Red"}
{"t":12.345,"type":"command","event":"start","name":"ScoreHigh","id":1234567}
{"t":12.900,"type":"command","event":"interrupt","name":"ScoreHigh","id":1234567}
{"t":13.100,"type":"note","detail":"driver took over"}
{"t":95.210,"type":"run","event":"end","loops":4760,"dropped":0,"bytes":812345}
```

`id` is the command's identity hash. It is unique among commands alive at the same time, but it can be
reused later in a run, so match a start to the next event with the same id rather than searching
globally.

`{"type":"run","event":"truncated"}` appears if the run hits the 32 MB cap. A run with no
`run/end` line was stopped hard, and its last line may be incomplete.

## Storage and limits

| Limit | Value |
| --- | --- |
| Runs kept on the robot | 25, oldest deleted |
| Bytes per run | 32 MB, then the log stops |
| Queue depth | 2048 entries |
| Flush interval | 2 s |

Logs go to internal storage because a Control Hub cannot write to a USB drive. Android blocks
third-party apps from portable storage except through a picker, and the permission that would allow it
needs a newer Android than the hub runs.

## Threading

`writeLoop()` samples the registered suppliers on the loop thread, formats one row, and hands the
bytes to a bounded queue. A daemon thread drains the queue and writes to storage. If the queue is
full, the row is dropped and a counter increases, rather than blocking the loop.

Measured cost is roughly 190 ns plus 27 ns per column, so a robot logging forty columns spends about
1.3 microseconds per loop out of 20 000.

## Retrieving logs

Connect by USB or join the robot's wifi, then:

```
python3 tools/pull_logs.py
```

Runs land in `logs/`. Runs already present are skipped.

| Option | Effect |
| --- | --- |
| `--list` | Show what is on the robot without copying |
| `--last N` | Copy only the newest N |
| `--force` | Copy again even if already local |
| `--delete-remote` | Delete from the robot after a verified copy |
| `--hub HOST:PORT` | Address to connect to, default `192.168.43.1:5555` |
| `--dest DIR` | Where to put them, default `logs/` |
| `--adb PATH` | Which adb to use |

A run counts as present when both `signals.csv` and `events.jsonl` exist locally. `meta.json` is not
part of that check, because a run that never wrote one would otherwise be copied again forever.

## Plotting

```
python3 tools/plot_run.py --latest
```

Prints a summary and writes `plot.html` in the run directory, then opens it. The page embeds the data
and the charting library, so it needs no internet connection.

| Option | Effect |
| --- | --- |
| `--latest` | Newest run in `logs/` |
| `--list-groups` | Print chart groups and column counts, then exit |
| `--only drive,lift` | Chart only these groups |
| `--exclude battery` | Chart everything except these |
| `--max-points N` | Thin to about N rows, default 20000, `0` disables |
| `--out FILE` | Write somewhere else |
| `--no-open` | Do not open a browser |

Charts share a cursor. Events are drawn as vertical lines, so a command start lines up against the
traces. Columns whose values are all 0 or 1 are drawn as square waves.

## Summary output

```
run 20260901-115434-TeleOp_Red
opMode TeleOp Red
started 2026-09-01T11:54:34 (hub clock, may be wrong)
rows 4760  duration 95.210 s
loop period mean 20.0 ms / median 20.0 / p95 21.0 / max 34.0  (mean 50.0 Hz)
loop numbers contiguous
dropped 0  bytes 812345
```

| Line | Meaning |
| --- | --- |
| `max` far above `median` | Something blocked the loop. Compare the time against the events. |
| `loop gaps` | Rows were dropped; the writer could not keep up |
| `dropped` above zero | Same, counted directly |
| `no run/end event` | Stopped hard or truncated; earlier data is still valid |
| `TRUNCATED at 32 MB cap` | The run hit the size limit |
| `empty fields: name N` | That supplier threw or produced an unwritable value |

A command timeline follows, one line per command with its duration and how it ended.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `no device; plug in USB or join the hub's wifi` | Nothing connected, or adb not running |
| `more than one device attached` | A phone or second hub is also connected. Unplug it or pass `--hub`. |
| `no logs at /sdcard/FIRST/logs` | No OpMode has run since this code was installed |
| `adb not found` | Install Android platform-tools, or pass `--adb` |
| Driver Station warning about the log | Storage full or unwritable; logging stops, the OpMode continues |
| `duplicate column` warning when plotting | Two subsystems registered the same signal name |
