# Troubleshooting

## Build errors

| Message | Cause |
| --- | --- |
| `Could not find com.pedropathing:revhub:...` | No internet on the first sync, or a version that does not exist. Pedro 3.x publishes to Maven Central; `com.pedropathing:ftc` stopped at 2.1.2 and was replaced by `revhub`. |
| `Unsupported class file major version` | Wrong JDK. The build needs JDK 17. |
| `Duplicate class com.arcrobotics.ftclib...` | FTCLib was added alongside SolversLib. Remove FTCLib. |
| `cannot find symbol` after pulling | Gradle sync has not run. Sync in Android Studio, or run the Gradle command again. |
| `error: cannot find symbol` naming a hardware class | An import is missing, or the class moved between SDK versions. |

## Runtime errors on the robot

| Symptom | Cause |
| --- | --- |
| OpMode does not appear on the Driver Station | Missing `@TeleOp` or `@Autonomous`, the class is abstract, or the app did not install. |
| Crash on Init naming a device | The name in `hardwareMap.get` does not match the robot configuration. Names are case sensitive. |
| Tuning page loads, then says the tuning server disconnected | Port 12649 is not reachable. The page serves from 10158 but runs the session over a websocket on 12649. |
| Tuning page does not load at all | Not on the robot's wifi, or the Robot Controller app is not running. The page is served by the app, so a restart drops it. |
| `IllegalStateException: Config variable has not been set` | A Foresight value with no default was left unset in `Constants`. Twelve of them are mandatory; the follower throws while it is being built. |
| `IllegalArgumentException: Too few control points` | A curve leg was given fewer than three points. `curveTo` needs at least one control point. |
| `IllegalArgumentException: Default commands must require their subsystem` | A default command was built without passing the subsystem as a requirement. |
| Nothing moves after Play | Nothing set a default command, or every command was cancelled. Check the events in the run log. |
| A mechanism runs at Init | Something is writing outputs in `sense()`. Only `act()` writes, and `act()` does not run before Play. |
| `a command that is part of a command group cannot be independently scheduled` | A command instance was placed in a group and also scheduled directly. Build a new one from the factory. |

## Behavior problems

| Symptom | Where to look |
| --- | --- |
| Robot drives backwards | The sign on a teleop axis. `GamepadEx.getLeftY()` already negates the raw axis; `getLeftX` and `getRightX` do not. |
| Blue autonomous drives to the wrong place | `Field.SYMMETRY`, then whether a waypoint needs blue pinned. |
| A mechanism reacts a loop late | A subsystem reading a value another subsystem produced in the same loop, built in the wrong order. Construction order sets sense order. |
| A sensor value never changes inside one loop | Bulk caching is cleared once per loop, so reads within a loop return the same value. |
| Loop rate drops | Check `loopHz()` on telemetry and the loop period in the run log summary. A supplier reading hardware, or an OpMode doing work outside a rate limit, are the usual causes. |
| A jam stalls autonomous | A command with no timeout. Add one. |

## Vision problems

See [Limelight](Limelight) for the full table. The three most common:

| Symptom | Cause |
| --- | --- |
| `fieldPose()` always null | No field map uploaded, wrong pipeline, or no tag in view |
| Position off by a constant amount | Camera mounting offsets not set in the web interface |
| Position axes swapped or mirrored | Pedro frame rotated relative to the field frame; fix `Field.toPedro` |

## Log retrieval problems

| Message | Cause |
| --- | --- |
| `no device; plug in USB or join the hub's wifi` | Nothing connected, or adb is not running |
| `more than one device attached` | A phone or second hub is connected. Unplug it or pass `--hub`. |
| `no logs at /sdcard/FIRST/logs` | No OpMode has run since this code was installed |
| `adb not found` | Install Android platform-tools, or pass `--adb` |
| `adb pull ... failed` | Wifi dropped or the disk is full. Nothing is deleted from the robot when a pull fails. |
| Driver Station warning about the log | Storage full or unwritable. Logging stops; the OpMode continues. |

## Test failures

| Symptom | Cause |
| --- | --- |
| `no device named "..." is registered` | The test did not create the fake before constructing the subsystem |
| `NullPointerException` on `voltageSensor` | The test needs `runner.voltageSensor(12.0)` |
| A test passes alone and fails in the suite | Static state leaking. Check the class has `@RobotTest`. |
| A timing test never finishes | The subsystem was built with `System::nanoTime` instead of a clock the test controls |
| Encoder does not move | The `FakeMotor` is not being stepped. Use `runner.motor(...)` or `runner.stepping(...)`. |

## Asking for help

Include the run log. `python3 tools/plot_run.py --latest` writes a single HTML file containing the
data, the charts, and the command timeline.
