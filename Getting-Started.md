# Getting Started

## Requirements

| Tool | Version |
| --- | --- |
| Android Studio | Any current release |
| JDK | 17 |
| Gradle | 9.1.0, supplied by the wrapper |
| Android SDK | Compile SDK 34, minimum SDK 24 |

The project compiles to Java 8 bytecode, which the Robot Controller runs. JDK 17 is only
needed to run the build itself.

## Cloning

```
git clone git@github.com:FutureForward-Robotics/Quickstart.git
cd Quickstart
```

Open the folder in Android Studio and wait for the Gradle sync to finish. The first sync downloads
the FTC SDK, Pedro Pathing, and SolversLib, so it needs an internet connection.

## Building

From the command line:

```
./gradlew :TeamCode:assembleDebug
```

Or press the Run button in Android Studio with `TeamCode` selected.

## Installing on a robot

1. Turn on the Control Hub.
2. Connect your computer to the Control Hub's wifi network, or plug into it by USB.
3. In Android Studio, select the `TeamCode` configuration and press Run.

On macOS the REV Hardware Client is unavailable, so the adb connection has to be made by hand.
`tools/deploy.py` does that and installs in one step:

```
python3 tools/deploy.py
```

See [tools/README.md](https://github.com/FutureForward-Robotics/Quickstart/blob/master/tools/README.md)
for the options.

The app installs and restarts. Your OpModes appear on the Driver Station under the group name given in
the `@TeleOp` or `@Autonomous` annotation.

## Running the tests

Most of this codebase can be tested without a robot.

```
./gradlew :TeamCode:test
```

Run this before you push. The repository also runs it automatically on every push and pull request
through `.github/workflows/build.yml`.

See [Off-Robot Testing](Off-Robot-Testing) for how to write them.

## Repository layout

```
TeamCode/src/main/java/org/firstinspires/ftc/teamcode/
    Robot.java              composition root, builds every subsystem
    field/                  field geometry, waypoints, routes
    opmodes/
        ForwardOpMode.java  base class for every OpMode
        teleop/             driver-controlled OpModes and the button map
        auto/               autonomous OpModes
        test/               diagnostic OpModes
    pedroPathing/           Pedro configuration, and the AutoTune tuners
    subsystems/             one class per mechanism
    util/                   helpers with no hardware of their own
TeamCode/src/test/java/...  off-robot tests and hardware fakes
tools/                      log retrieval and plotting scripts
docs/                       short-form documentation
```

## First change

Adding a signal to the run log is a safe first change. It affects nothing else.

1. Open a subsystem in `subsystems/`.
2. Find its `logSignals` method, or add one.
3. Add a line: `log.addSignal("name.value", () -> field);`
4. Run `./gradlew :TeamCode:test` to confirm nothing broke.
5. Deploy, run an OpMode for a few seconds, then pull and plot the log.

See [Run Logs](Run-Logs).

## Git workflow

The default branch is `master`. Remotes:

| Remote | Points at |
| --- | --- |
| `origin` | `FutureForward-Robotics/Quickstart`, the team repository |
| `upstream` | `Pedro-Pathing/Quickstart`, the repository this was forked from |
| `ftc-sdk` | `FIRST-Tech-Challenge/FtcRobotController`, the root of the fork chain |

To see whether Pedro Pathing has published changes:

```
git fetch upstream
git log --oneline HEAD..upstream/master
```

Do not merge `upstream/master` directly. The two histories only share the FTC SDK base, and upstream
carries an older SDK version and no SolversLib dependency. Copy the specific files or dependency
lines you want instead.
