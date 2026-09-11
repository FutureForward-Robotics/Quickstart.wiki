# Pedro Pathing Setup

Pedro Pathing arrives as a Gradle dependency. This repository holds the configuration and the
tuners:

| File | Contents |
| --- | --- |
| `pedroPathing/Constants.java` | The drivetrain, localizer and algorithm configs, and `createFollower` |
| `pedroPathing/Tuning.java` | The list of tuners AutoTune offers |
| `pedroPathing/procedures/` | Pedro's tuning procedures, copied from upstream |

The files in `procedures/` come from `Pedro-Pathing/Quickstart` and are not modified locally. When
upstream publishes changes, copy them across rather than merging.

## Current versions

| Dependency | Version |
| --- | --- |
| `com.pedropathing:revhub` | 3.0.0 |
| `com.pedropathing:tuning` | 1.0.0 |

These are set in `build.dependencies.gradle`. `revhub` is the hardware layer and brings
`com.pedropathing:core` with it. `tuning` is AutoTune, and it needs the
`repo.dairy.foundation/releases` repository for Sloth, the class scanner it uses.

Pedro 2.x used `com.pedropathing:ftc`, `com.pedropathing:telemetry` and `com.bylazar:fullpanels`.
All three are gone: the tuning page replaced the Panels menu.

## Constants

Each piece of hardware has a config object, built with a lambda that sets the fields you care about:

```java
public static final MecanumConfig drivetrainConfig =
        new MecanumConfig(
                c -> {
                    c.frontLeftName.set("leftFront");
                    c.frontRightName.set("rightFront");
                    c.backLeftName.set("leftRear");
                    c.backRightName.set("rightRear");
                    c.frontLeftDirection.set(DcMotorSimple.Direction.REVERSE);
                    c.backLeftDirection.set(DcMotorSimple.Direction.REVERSE);
                    c.frontRightDirection.set(DcMotorSimple.Direction.FORWARD);
                    c.backRightDirection.set(DcMotorSimple.Direction.FORWARD);
                });
```

`PinpointConfig` and `ForesightConfig` have the same shape. The three come together in the
follower:

```java
public static Follower createFollower(HardwareMap hardwareMap) {
    return new Follower(localizer(hardwareMap), drivetrain(hardwareMap), algorithm());
}
```

`localizer`, `drivetrain` and `algorithm` are separate factories because the AutoTune procedures
build them on their own, without a follower.

`Drive` calls `Constants.createFollower(hardwareMap)`, so this is the only place the follower is
built.

> **Warning**
> Twelve Foresight values have no defaults: the four translational and heading controllers, the
> brake and coast controllers, the three sets of brake coefficients, the maximum achievable forward
> and strafe velocity, and the natural forward and strafe deceleration. If one is missing, building
> the follower throws `IllegalStateException: Config variable has not been set`.
>
> The values checked in are placeholders that let the code compile. They do not describe any robot,
> so paths will be followed badly until AutoTune replaces them.

## Tuning

Tune after the drivetrain is mechanically finished. The numbers depend on weight, wheel condition,
and where the odometry pods sit, so a rebuild invalidates them.

The Robot Controller serves the tuning page on port 10158 for as long as the app is running. There
is no OpMode to select: join the robot's wifi and open `http://192.168.43.1:10158` on a Control
Hub. The page starts the OpModes each tuner needs and walks you through every step.

The page is a React app compiled into the library and served out of the app's own assets, so it
needs no internet. Everything interactive runs over a second connection, a websocket on port
**12649**, which is what carries the questions each tuner asks and the results it sends back. Both
ports have to be reachable from your laptop: if 12649 is blocked the page loads and then reports
that the tuning server disconnected.

Run the tuners in this order:

1. **Mecanum Drivetrain.** Spins each motor in turn so you can record which way it turns. Nothing
   downstream works until the directions are right.
2. **Pinpoint Localizer.** Pod directions, then the pod offsets, which it finds by having you spin
   the robot 180 degrees.
3. **Foresight.** Drives the robot to measure maximum velocity, natural deceleration, braking, and
   the translational and heading gains.
4. **Tests.** Line, curve, interpolation, localization and hold tests, to check the result.

Each tuner ends by printing a block of Java. Paste it over the matching config in `Constants.java`.

`Tuning.java` decides which tuners appear. A tuner is a static method that takes no arguments and
returns a `Procedure`:

```java
@Tuner(name = "Foresight")
public static Procedure foresight() {
    return new ForesightTuner(Constants::localizer, Constants::drivetrain);
}
```

A scanner finds annotated methods when the app loads, so there is nothing to register. Only the
tuners for the hardware this template wires are present. For OTOS, OctoQuad, two- or three-wheel
odometry, or swerve, copy the matching procedure from Pedro's Quickstart into
`pedroPathing/procedures` and add a method for it.

## Per-path limits

A limit is a modifier taken from the config variable it changes:

```java
drive.follow(route.lineTo(Waypoints.SCORE)
        .with(Constants.algorithmConfig.maxPathSpeed.at(0.5)));
```

That holds the leg to half the robot's top speed and puts the previous limit back when the path
ends, so one slow leg does not affect the next. `maxPathSpeed` is a fraction of what the robot can
do. For an absolute limit use `maxVelocityConstraint`, in inches per second.

Pedro 2.x had no working equivalent. A `PathConstraints` object handed to a `PathBuilder` was
overwritten by a shared static default when the chain was built, and `setBrakingStrength` only
appeared to work because it mutated that shared instance. That is why `Route` used to refuse
per-leg options. The restriction is gone.

## Checking versions against upstream

```
git fetch upstream
git log --oneline HEAD..upstream/master
git diff HEAD...upstream/master -- build.dependencies.gradle
```

Do not merge `upstream/master`. The histories only share the FTC SDK base, upstream carries an older
SDK, and its dependency file has no SolversLib. Copy the Pedro lines and the files in `procedures/`
instead, then run the tests.
