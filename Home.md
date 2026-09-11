# Firestorm Robot Code

Documentation for the robot code in
[FutureForward-Robotics/Quickstart](https://github.com/FutureForward-Robotics/Quickstart).

The repository is a fork of [Pedro-Pathing/Quickstart](https://github.com/Pedro-Pathing/Quickstart),
which is based on the FIRST Tech Challenge `FtcRobotController` app. Pedro Pathing arrives as a
Gradle dependency.

## Contents

Read these in order if you are new to the codebase.

1. [Getting Started](Getting-Started)
2. [Robot Code Structure](Robot-Code-Structure)
3. [Writing a Subsystem](Writing-a-Subsystem)

Reference pages:

| Page | Contents |
| --- | --- |
| [Commands](Commands) | Scheduling, requirements, default commands, groups |
| [Autonomous and Paths](Autonomous-and-Paths) | Waypoints, alliance mirroring, building routes |
| [Off-Robot Testing](Off-Robot-Testing) | Running the loop on your computer with fake hardware |
| [Run Logs](Run-Logs) | Recording data on the robot and reviewing it afterward |
| [Limelight](Limelight) | Camera setup, aiming, and correcting odometry |
| [Pedro Pathing Setup](Pedro-Pathing-Setup) | Configuration, AutoTune order, per-path limits |
| [New Season Checklist](New-Season-Checklist) | What to change when the game changes |
| [Troubleshooting](Troubleshooting) | Build and runtime errors |

## Commands

```
python3 tools/deploy.py                   # upload over wifi
./gradlew :TeamCode:test                  # run the off-robot tests
./gradlew :TeamCode:assembleDebug         # build the app
python3 tools/pull_logs.py                # copy run logs off the robot
python3 tools/plot_run.py --latest        # chart the newest run
```

## Conventions

Subsystems read sensors in `sense()` and write outputs in `act()`. Every subsystem senses before any
subsystem acts, so all of them see the same sensor values within a loop.

Classes that measure time take a clock as a constructor parameter, usually `LongSupplier nanos`, so
tests can advance time without waiting.

Field positions are written in red coordinates. Blue positions are derived from `Field.SYMMETRY`
unless pinned individually.

## Related documentation

The repository has a `docs/` folder with shorter versions of these pages. Update `docs/` when you
change behavior, since it sits next to the code. This wiki holds the longer explanations, worked
examples, and file format reference.
