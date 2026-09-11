# Autonomous and Paths

## Coordinates

Pedro Pathing measures the field in inches from a corner. Both axes run 0 to 144. Headings are
radians, counter-clockwise positive.

`Field.WIDTH_IN` holds the field size. `Field.normalize(double rad)` wraps an angle into
`[-pi, pi)`.

There are two heading ranges and they are not interchangeable. A `Pose` stores an absolute heading
as `[0, 2pi)`, so `pose.heading()` is never negative. A heading *difference* uses `[-pi, pi)`, where
the sign is the direction to turn and the magnitude is the shortest path, which is what
`Field.normalize` is for. Every heading error in the code goes through it. Normalizing a value on
its way into a `Pose` does nothing, because the constructor re-wraps it, so `Waypoint.heading` and
`Waypoint.pose().heading()` report the same direction as different numbers below zero.

The FIRST Tech Challenge field coordinate system is different: the origin is the center of the field
and distances are metric. Only the camera reports positions that way, and `Field.toPedro` converts
them. See [Limelight](Limelight).

## Waypoints

Write every position in red coordinates. Blue is derived.

```java
public final class Waypoints {
    public static final Waypoint START = Waypoint.red("start", 119.4, 128.8, 225);
    public static final Waypoint SCORE = Waypoint.red("score", 99.5, 98.9, 240);
    public static final Waypoint GATE = Waypoint.red("gate", 129.0, 59.0, 148);
}
```

The heading argument is degrees, converted internally. `Waypoint` is immutable.

### Alliance mirroring

`Field.SYMMETRY` decides how blue is derived:

| Value | Transform |
| --- | --- |
| `MIRROR_X` | Reflects across the field's vertical center line |
| `MIRROR_Y` | Reflects across the horizontal center line |
| `ROTATIONAL` | Rotates the field half a turn |

Set it once per season, after looking at the field drawing. A reflection reverses handedness, so a
path that curves left on red curves right on blue. A rotation preserves it.

### Pinning a blue value

Fields are often not perfectly symmetric, and measuring both sides is more reliable than assuming.

```java
public static final Waypoint DEPOT =
        Waypoint.red("depot", 12, 60, 180).blue(20, 84, 180);
```

`blueDriftInches()` reports how far a pinned value sits from where the symmetry would have placed it.
A large number usually means a typo; a small one is a real measurement.

| Method | Returns |
| --- | --- |
| `pose(Alliance)` | The Pedro pose for that alliance |
| `x(Alliance)`, `y(Alliance)`, `heading(Alliance)` | Individual components |
| `distanceTo(Waypoint, Alliance)` | Inches between two waypoints |
| `distanceTo(Pose, Alliance)` | Inches from a live pose |
| `isBluePinned()` | Whether blue was pinned rather than derived |
| `blueDriftInches()` | Distance between the pinned blue value and the mirrored one |

## Routes

A `Route` builds path legs from waypoints. Each leg starts where the previous one ended, so there are
no gaps.

```java
Route route = robot.drive.route(alliance(), Waypoints.START);

Path first = route.lineTo(Waypoints.SCORE);
Path toGate = route.curveTo(Waypoints.GATE, Waypoints.GATE_CONTROL);
Path back = route.reversedCurveTo(Waypoints.SCORE, Waypoints.MID);
```

| Method | Produces |
| --- | --- |
| `lineTo(next)` | A straight leg |
| `curveTo(next, via...)` | A Bezier curve through the control points |
| `reversedCurveTo(next, via...)` | A curve driven backwards, heading following the tangent |
| `continuousTo(next...)` | One path across several waypoints, braking only at the last |
| `jumpTo(next)` | Moves the cursor without emitting a leg |

Heading interpolation is chosen from the waypoints. If the two headings match, the heading is held
constant. Otherwise it interpolates linearly across the leg.

`jumpTo` exists for when the robot is repositioned by something other than a path, such as being
pushed against a wall or having odometry re-seeded.

> **Warning**
> `curveTo` needs at least one control point. Pedro throws `IllegalArgumentException: Too few
> control points` when a curve gets fewer than three, so a missing control point fails the OpMode
> at init instead of driving strangely.

### Crossing several waypoints without stopping

Following one leg at a time means the robot brakes at every waypoint. `continuousTo` returns a
single path whose segments each keep their own heading interpolation, so the robot brakes once, at
the end:

```java
drive.follow(route.continuousTo(Waypoints.MID, Waypoints.GATE, Waypoints.SCORE));
```

Use it wherever nothing has to happen at the intermediate waypoints. If a mechanism has to act
there, keep separate legs.

`Paths.through(poses...)` is a different thing: it smooths one curve through the poses and takes a
single heading interpolation for the whole path, so the waypoints' own headings are lost.

### Per-leg limits

A limit is a modifier, taken from the config variable it changes and applied to the path:

```java
drive.follow(route.lineTo(Waypoints.SCORE)
        .with(Constants.algorithmConfig.maxPathSpeed.at(0.5)));
```

`maxPathSpeed` is a fraction of the robot's top speed, so that leg runs at half pace.
`maxVelocityConstraint` takes inches per second instead. Either way the limit applies while that
path runs and reverts when it ends, so it cannot leak into the next leg. `RouteTest` pins that
behaviour.

> **Warning**
> `Path.linear` takes the END heading first: `linear(a, b)` starts at `b` and finishes at `a`. This
> is the reverse of Pedro 2.x's `setLinearHeadingInterpolation(start, end)`. `Route` hides it, but
> code that builds paths directly has to get the order right.

## Writing an autonomous

```java
public abstract class TwoGateAuto extends ForwardOpMode {

    private static final long PATH_TIMEOUT_MS = 4000;

    protected Robot robot;
    private Route route;

    protected abstract Alliance alliance();

    @Override
    protected void configure() {
        robot = new Robot(hardwareMap, alliance(), Waypoints.START);
        route = robot.drive.route(alliance(), Waypoints.START);

        schedule(
                new SequentialCommandGroup(
                        robot.drive.follow(route.lineTo(Waypoints.SCORE), 1.0, PATH_TIMEOUT_MS),
                        robot.shooter.fire(),
                        robot.drive.follow(route.curveTo(Waypoints.GATE, Waypoints.GATE_CONTROL))));
    }
}
```

Then one entry point per alliance:

```java
@Autonomous(name = "Red Two Gate", group = "match")
public class AutoRedTwoGate extends TwoGateAuto {
    @Override
    protected Alliance alliance() {
        return Alliance.RED;
    }
}
```

Build paths in `configure()`. Path construction allocates and does trigonometry,
and doing it mid-match costs loop time.

## Carrying the pose into teleop

`PoseStore` holds the pose across the OpMode boundary. `Drive.sense()` saves it every loop, and the
teleop constructor of `Robot` reads it:

```java
public Robot(HardwareMap hardwareMap, Alliance alliance, Waypoint start) {
    PoseStore.clear();                                     // auto: start fresh
    this.drive = new Drive(hardwareMap, start.pose(alliance));
}

public Robot(HardwareMap hardwareMap, Alliance alliance) {
    this.drive = new Drive(hardwareMap);                   // teleop: resume
}
```

`PoseStore.isPresent()` reports whether a stored pose exists. Nothing checks how old it is, so a
teleop run started twice in a row resumes from the first run's final pose.

## Testing routes

`Route` needs no follower at all: a leg is a plain `Path`. That makes route geometry testable
off-robot:

```java
@Test
void everyLegStartsWhereTheLastOneEnded() {
    Route route = Route.from(Alliance.RED, Waypoints.START);

    Path first = route.lineTo(Waypoints.SCORE);
    Path second = route.lineTo(Waypoints.GATE);

    assertEquals(first.curve.endPoint().x(), second.curve.startPoint().x(), 1e-9);
}
```

Test the geometry: leg continuity, control point order, which side a heading
interpolates to, and that blue is where you expect.
