# Limelight

The Limelight 3A runs its own vision processing and reports results to the Robot Controller. This
repository wraps it in `Vision`, which reads the camera once per loop, and `PoseFusion`, which uses
the camera's position estimate to correct odometry.

The camera supports two uses with very different setup requirements.

**Aiming** needs the camera named in the robot configuration and a pipeline selected. The camera
reports the angle to what it sees and you turn until that angle is zero.

**Field position** needs the field map, the camera's mounting offsets, and a robot heading that agrees
with the field coordinate system. If any of those is wrong the camera reports a position that looks
reasonable and is not correct.

## Setup

1. Plug the Limelight into a USB port on the Control Hub. It presents itself as an ethernet device.
2. On the Robot Controller configuration screen, find it in the device list and name it `limelight`.
   The number shown below the name is the address the Limelight assigned to the Control Hub, not the
   Limelight's own address.
3. Open `http://limelight.local:5801` from a computer on the same network.
4. Create or select a pipeline. For AprilTags, use an AprilTag pipeline and note its index.
5. For field position, upload this season's field map and enter the camera's mounting position
   relative to the center of the robot: forward, right, and up offsets plus yaw, pitch, and roll.

> **Warning**
> Skipping step 5 produces no error. The camera reports its own position rather than the robot's, so
> every estimate is off by the distance from the robot center to the camera.

## Adding to an OpMode

```java
@Override
protected void configure() {
    robot = new Robot(hardwareMap, alliance());
    vision = new Vision(new LimelightCamera(hardwareMap, "limelight"), robot.drive);
}

@Override
protected void logSignals(RunLog log) {
    vision.logSignals(log);
}
```

Construct `Vision` after the drivetrain. It hands the drivetrain's heading to the camera and needs the
heading from this loop rather than the previous one.

`Vision` is not part of `Robot`. `hardwareMap.get` throws when the configuration has no device named
`limelight`, so putting it in the composition root would stop every OpMode on a robot with no camera.

## Reading targets

```java
double bearing = vision.txForTag(24);
if (!Double.isNaN(bearing)) {
    turret.nudge(-bearing * KP);
}
```

| Method | Returns |
| --- | --- |
| `hasTarget()` | A target was seen in a frame newer than `MAX_STALENESS_MS` |
| `tx()`, `ty()` | Crosshair angles in degrees, positive right and up, NaN with no target |
| `sawTag(int id)` | Whether that tag is in the current frame |
| `txForTag(int id)` | Angle to one tag, NaN when it is not in frame |
| `sample()` | The whole reading, including the tag list |
| `fieldPose()` | Trusted field position, or null |
| `pipeline(int index)` | Switch pipelines |

Methods return NaN rather than zero when there is no target. Zero means dead ahead, and a mechanism
told to go to zero when nothing is visible will move to the wrong place.

`Vision` reads the camera exactly once per loop and answers every question from that reading. Do not
call `getLatestResult()` yourself: two reads in one loop can return different frames, so an angle and
a position taken together may describe different moments.

Since SDK 11.2, `getLatestResult()` returns a non-null result even before the camera has been reached.
Check `isValid()`, not null. `Vision` does this for you.

## Field position

```java
Pose seen = vision.fieldPose();
if (seen != null) {
    // Pedro coordinates, same as the rest of the code
}
```

`fieldPose()` returns null unless the frame is valid, no older than `MAX_STALENESS_MS`, has at least
one tag contributing, and those tags average closer than `MAX_POSE_DISTANCE_IN`.

### Coordinate conversion

The camera reports positions in the FIRST Tech Challenge field coordinate system: origin at the center
of the field, X parallel to the red wall, Y away from it, distances metric. Pedro Pathing uses inches
from a corner, 0 to 144 on both axes.

`Field.toPedro(Position, yawDegrees)` performs the conversion. It reads the `DistanceUnit` carried by
the `Position` rather than assuming metres, adds half the field width to both axes, and converts the
yaw from degrees to wrapped radians.

> **Warning**
> `Field.toPedro` assumes the field X axis matches Pedro's X axis. Check this once per season with the
> Vision Check OpMode. If the team's Pedro frame is rotated relative to the field, this function is
> where to fix it.

### MegaTag2

`Vision.sense()` sends the robot's heading to the camera and then reads a frame:

```java
camera.orient(Math.toDegrees(motion.pose().getHeading()));
sample = camera.read();
```

MegaTag2 solves position using the heading it was last given, so the order matters. Two
mistakes are easy here and both produce plausible wrong answers:

- Reading before orienting. The solver uses whatever heading it had, or none.
- Passing radians. The API takes degrees.

The frame that comes back was captured before this call, so it reflects the previous heading. That is
inherent to a camera that runs its own pipeline, and it is one reason positions are treated as
approximate.

Because MegaTag2 is given the heading and solves against it, the heading it returns is close to the
one it was handed. A heading correction has to come from MegaTag1, which this wrapper does not carry.

## Correcting odometry

Odometry drifts over a match. The camera does not drift but is noisier, and it reports where the robot
was when the frame was captured. `PoseFusion` combines them.

```java
fusion = new PoseFusion(vision, robot.drive, robot.drive::setPose, System::nanoTime);
```

Construct it after `Vision`.

### Latency compensation

`PoseBuffer` keeps one second of odometry poses against the clock. Each frame's error is measured
against the odometry pose from the capture instant, and the resulting correction is applied to the
current pose.

Without this, a frame is compared against a pose from up to 100 ms later. At 40 in/s that is 4 inches
of error that grows with speed, and it pushes odometry away from the truth in the direction of travel.

### Partial correction

A quarter of the error is applied per frame, set by `TRANSLATION_GAIN`.

Pedro's `PoseTracker.setPose` resets the localizer offset but leaves `previousPose` and
`previousPoseTime` alone, so the next `update()` measures velocity across the change. A six inch jump
at 50 Hz reads as 300 in/s for one loop, and the follower drives on that velocity.

### Rejection

| Condition | Result |
| --- | --- |
| No trusted pose from `Vision` | Nothing happens |
| Disagreement over `MAX_ERROR_IN` | Counted in `rejections()`, not applied |
| Same capture time as the last applied frame | Skipped |

The duplicate check matters because staleness grows every loop while the frame does not change.
Applying the same frame repeatedly counts one measurement many times and over-corrects.

| Method | Returns |
| --- | --- |
| `corrections()` | Frames accepted and applied |
| `rejections()` | Frames rejected for disagreeing too much |
| `lastErrorIn()` | Distance between the last frame and odometry at capture time |

## Verification

Run the **Vision Check** OpMode in the `test` group. Drive to a measured spot, stop, and read the
telemetry.

```
odometry          Pose(72.00, 36.00, 90.0)
camera            Pose(71.60, 36.30, 90.0)
delta now         x -0.4  y +0.3  heading +0.0 deg
tags              2
avgTagDist        41.3 in
staleness         38 ms
fusion            84 applied, 0 rejected
error at capture  0.5 in
```

| Observation | Cause |
| --- | --- |
| `no trusted pose`, tags 0 | Wrong pipeline, no tag in view, or no field map uploaded |
| Constant offset in x and y | Camera mounting offsets in the web interface are wrong |
| x and y swapped, or one sign flipped | Pedro frame rotated relative to the field frame; fix `Field.toPedro` |
| Heading off by a fixed amount | Odometry started from the wrong heading |
| `delta now` large, `error at capture` small | Normal while driving; latency is being compensated |
| All rejected, none applied | Disagreement above `MAX_ERROR_IN`; check the axis mapping first |

Press Y to set odometry to the camera estimate in one step. It refuses above 4 in/s.

## Constants

| Constant | Default | Change when |
| --- | --- | --- |
| `Vision.MAX_STALENESS_MS` | 100 | Rarely |
| `Vision.MAX_POSE_DISTANCE_IN` | 96 | Set from the `avgTagDist` values seen on this year's field |
| `PoseFusion.TRANSLATION_GAIN` | 0.25 | Lower if the robot twitches when a correction lands |
| `PoseFusion.MAX_ERROR_IN` | 24 | Lower once the normal error is known |
| `PoseFusion.HEADING_GAIN` | 0 | Leave at zero while using MegaTag2 |
| `LimelightCamera.DEFAULT_POLL_RATE_HZ` | 100 | Rarely; this is the camera maximum |

## Kalman filtering

`PoseFusion` applies a fixed gain rather than running a Kalman filter.

Compute is not the constraint. A three-state planar filter costs well under a microsecond per loop on
this hardware.

Pedro owns the pose. The follower drives on `PoseTracker.getPose()`, and the only way to use an
outside estimate is to write it back through `setPose`, so any filter produces a correction whatever
its internals.

A Kalman filter weighs measurement noise against process noise, and neither has been measured on this
robot. With invented covariances it behaves like a fixed gain with more code and more ways to be
wrong. Measuring them means logging `fusion.errorIn` across several practice matches and measuring
odometry drift over a known loop.
