# Pedro Pathing Setup

Pedro Pathing arrives as a Gradle dependency. This repository holds two files for it:

| File | Contents |
| --- | --- |
| `pedroPathing/Constants.java` | `FollowerConstants`, `PathConstraints`, and `createFollower` |
| `pedroPathing/Tuning.java` | Pedro's tuning OpModes, copied from upstream |

`Tuning.java` comes from `Pedro-Pathing/Quickstart` and is not modified locally. When upstream
publishes changes, copy the file across rather than merging.

## Current versions

| Dependency | Version |
| --- | --- |
| `com.pedropathing:ftc` | 2.1.2 |
| `com.pedropathing:telemetry` | 1.0.0 |
| `com.bylazar:fullpanels` | 1.0.12 |

These are set in `build.dependencies.gradle`.

## Constants

The file starts at Pedro's defaults:

```java
public class Constants {
    public static FollowerConstants followerConstants = new FollowerConstants();

    public static PathConstraints pathConstraints = new PathConstraints(0.99, 100, 1, 1);

    public static Follower createFollower(HardwareMap hardwareMap) {
        return new FollowerBuilder(followerConstants, hardwareMap)
                .pathConstraints(pathConstraints)
                .build();
    }
}
```

Tuning fills this in: the drivetrain type and motor names, the localizer, mass, and the PIDF
coefficients the tuners produce. Until then the follower will drive, badly.

`Drive` calls `Constants.createFollower(hardwareMap)`, so this is the only place the follower is
built.

## Tuning order

Tune after the drivetrain is mechanically finished. The numbers depend on weight, wheel condition, and
where the odometry pods sit, so a rebuild invalidates them.

The tuning OpModes appear on the Driver Station in a Panels menu, grouped into Localization,
Automatic, and Manual sections. Follow the [Pedro Pathing
documentation](https://pedropathing.com/) for the procedure of each one. The order that matters:

1. **Localization.** Get the robot's reported position correct first. Nothing downstream can work
   before this. Push the robot a measured distance forward and sideways, and confirm the reported
   distance matches. The Offsets Tuner and the forward and lateral tuners cover this.
2. **Automatic tuners.** These drive the robot and derive velocity and acceleration values.
3. **Manual PIDF tuners.** Translational, heading, and drive PIDF, in that order. Each has telemetry
   showing its error.
4. **Line and curve tests.** Drive a straight line and a curve and watch whether the robot holds the
   path.
5. **Predictive braking.** Adjusts how early the robot decelerates.

Record every value in `Constants.java` as you go. A tuner's output is lost when the OpMode stops.

> **Warning**
> The lateral tuner's direction labels were wrong in earlier versions and were corrected upstream. If
> a lateral value comes out negative when you expect positive, check which direction the OpMode asked
> you to push.

## Path constraints

`PathConstraints(0.99, 100, 1, 1)` is `tValueConstraint`, `timeoutConstraint`, `brakingStrength`,
`brakingStart`.

These are shared by every path built without explicit constraints.

> **Warning**
> `PathConstraints.defaultConstraints` is a static instance shared across the process, and
> `PathChain`'s constructor reassigns every path's constraints to it during `build()`. A constraint
> given to a `PathBuilder` does not survive. `PathBuilder.setBrakingStrength` appears to work only
> because it mutates the shared instance, which changes braking for every path.
>
> This is why `Route` has no per-leg braking option. `RouteTest` includes a test that fails if a
> future Pedro version changes the behavior.

## Checking versions against upstream

```
git fetch upstream
git log --oneline HEAD..upstream/master
git diff HEAD...upstream/master -- build.dependencies.gradle
```

Do not merge `upstream/master`. The histories only share the FTC SDK base, upstream carries an older
SDK, and its dependency file has no SolversLib. Copy the Pedro lines and `Tuning.java` instead, then
run the tests.
