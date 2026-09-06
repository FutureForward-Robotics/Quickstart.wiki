# Robot Code Structure

Every OpMode in this repository follows the same structure.

## OpMode lifecycle

`ForwardOpMode` extends SolversLib's `CommandOpMode`, which extends `LinearOpMode`. The stages run in
this order:

| Stage | When | What runs |
| --- | --- | --- |
| `initialize()` | Once, on Init | Framework setup, then your `configure()` |
| `initialize_loop()` | Repeatedly, Init to Play | Inputs, `senseAll()`, scheduler |
| `run()` | Repeatedly, after Play | Inputs, `senseAll()`, scheduler, `actAll()`, log |
| `end()` | Once, on Stop | Closes the run log |

`initialize()` is final. It performs these steps in order:

1. Reset the command scheduler.
2. Clear the subsystem registry.
3. Collect the Lynx modules and set bulk caching to `MANUAL`.
4. Wrap `gamepad1` and `gamepad2` in `GamepadEx` as `driver` and `operator`.
5. Call `configure()`.
6. Open the run log and register signals.

Steps 1 and 2 must happen before any subsystem is constructed, which is why `configure()` is a
separate method rather than something you write in a constructor.

> **Note**
> Nothing moves during `initialize_loop()`, because `actAll()` is not called until Play. Sensors are
> read, so telemetry during Init shows live values.

## Loop order

`run()` performs the same five steps every loop:

```
1. refreshInputs()      clear the bulk cache, read gamepads, tick the loop timer
2. senseAll()           every subsystem reads its sensors
3. scheduler run        button bindings fire, command bodies execute
4. actAll()             every subsystem writes its outputs
5. writeLoop()          one row appended to the run log
```

At 50 Hz this whole sequence has 20 ms to complete. `loopHz()` reports the measured rate, and the run
log records it.

## Methods available in an OpMode

| Method | Purpose |
| --- | --- |
| `configure()` | You implement this. Build subsystems, set defaults, bind buttons. |
| `logSignals(RunLog log)` | Optional. Register signals for things outside the subsystem registry. |
| `dtSeconds()` | Seconds since the previous loop |
| `loopHz()` | Measured loop rate |
| `loopId()` | Loop counter as a `LongSupplier`, for caching per-loop computations |
| `telemetryDue(long intervalMs)` | True at most once per interval |
| `log()` | The run log |

## Bulk caching

The Control Hub talks to motors and sensors over a serial bus. Reading one value at a time costs a
round trip each. Bulk caching reads a whole hub's worth of data in one transaction.

The mode is set to `MANUAL` and the cache is cleared once, at the top of each loop. Every read within
one loop returns the same cached value.

> **Warning**
> Do not wait for a sensor to change inside a single `sense()` call. The value cannot change until
> the next loop clears the cache, so the wait never ends.

## Subsystems

A subsystem extends `ForwardSubsystem` and implements `sense()` and `act()`.

`sense()` reads sensors and stores the values in fields. It must not write to any output.

`act()` writes to motors and servos, using the fields `sense()` stored and whatever target a command
has set.

Registration is automatic. `ForwardSubsystem`'s constructor adds the instance to a static registry,
and `ForwardOpMode.initialize()` clears that registry before your subsystems are built.

| Static method | Purpose |
| --- | --- |
| `senseAll()` | Calls `sense()` on every registered subsystem |
| `actAll()` | Calls `act()` on every registered subsystem |
| `registerSignals(RunLog)` | Calls `logSignals` on every registered subsystem |
| `resetRegistry()` | Empties the registry |
| `registeredCount()` | Number of registered subsystems |

`periodic()` is final and empty. SolversLib calls it from the scheduler, which happens between the
sense and act phases, so using it would break the two-phase guarantee.

## Sense and act phases

Consider two mechanisms where one reads a sensor the other affects. If each mechanism read and wrote
in a single method, the second one to run would see the state the first one just changed. The
resulting behavior would depend on the order the subsystems happened to be constructed in, and would
change if someone reordered two lines in `configure()`.

Separating the phases removes that. All sensing happens, then all acting happens. Every subsystem sees
the same snapshot.

## Construction order

Construction order sets the order of `sense()` and `act()` calls. It matters in one case: when a
subsystem consumes a value another subsystem produced during its own `sense()`.

The camera is the example. `Vision` hands the drivetrain's heading to the Limelight, so it needs the
heading from this loop rather than the previous one:

```java
robot = new Robot(hardwareMap, alliance());        // builds Drive
vision = new Vision(camera, robot.drive);          // senses after Drive
fusion = new PoseFusion(vision, robot.drive, robot.drive::setPose, System::nanoTime);
```

## Per-loop computation

Some code reads no hardware and writes no outputs. An aiming solver that converts a robot position
into a turret angle is an example. This is not a subsystem. Make it a plain class that recomputes at
most once per loop:

```java
public final class Aim {

    private final LongSupplier loopId;
    private long solvedLoop = Long.MIN_VALUE;
    private double turretDegrees;
    private double hoodDegrees;

    private void solve() {
        long loop = loopId.getAsLong();
        if (solvedLoop == loop) {
            return;
        }
        solvedLoop = loop;
        // compute and assign every output field
    }

    public double turretDegrees() {
        solve();
        return turretDegrees;
    }

    public double hoodDegrees() {
        solve();
        return hoodDegrees;
    }
}
```

Every getter calls `solve()` first. The first caller in a loop pays for the computation and the others
read stored values. Because the guard compares against the loop counter, the answer can never be
stale, and two callers in the same loop cannot get answers computed from different sensor data.

Three rules make this work:

- Keep the fields private. A getter that returns a field without calling `solve()` silently serves
  the previous loop's answer.
- Assign `solvedLoop` before computing. If the computation throws, the next getter in the same loop
  retries and throws again, rather than returning half-updated fields.
- Use a sentinel the counter cannot reach, such as `Long.MIN_VALUE`. `LoopTimer.count()` starts at 0
  and reaches 1 on the first tick, so `0` would look like an answer that had already been computed.

Register its values from the OpMode's `logSignals`, since it is not in the subsystem registry.
