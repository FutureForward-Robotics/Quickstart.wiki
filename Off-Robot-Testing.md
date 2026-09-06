# Off-Robot Testing

The robot loop runs on your computer against fake hardware. This catches sign errors, state machine
mistakes, and timing bugs without a robot.

```
./gradlew :TeamCode:test                                        # everything
./gradlew :TeamCode:testDebugUnitTest --tests '*LiftTest*'      # one class
```

Tests are JUnit 5. They live in `TeamCode/src/test/java/...`, in the same package as the class under
test.

## The harness

Annotate the class `@RobotTest` and take a `LoopRunner` parameter. The annotation clears the command
scheduler and the subsystem registry before and after every test, so tests cannot affect each other
through those statics.

```java
@RobotTest
class LiftTest {

    @Test
    void raisesToTheCommandedPosition(LoopRunner runner) {
        runner.motor("lift");
        Lift lift = new Lift(runner.hardwareMap());

        lift.to(1500).schedule();
        runner.until(lift::atTarget, 500);

        assertEquals(1500, lift.position(), 20);
    }
}
```

`runner.hardwareMap()` returns a stand-in `HardwareMap`. A real one calls native code and throws off
the robot. Looking up a name that was not registered, or the wrong type for a name, throws.

## Running the loop

| Method | Effect |
| --- | --- |
| `loop()` | One loop: `senseAll()`, scheduler, `actAll()`, then step fake hardware |
| `loops(int n)` | `n` loops |
| `until(BooleanSupplier done, int maxLoops)` | Loops until true; fails the test at the limit |
| `elapsedSeconds()` | Simulated seconds since the runner was created |
| `loopCount()` | Loops run so far |
| `reset()` | Clears the scheduler and registry, called by `@RobotTest` |

The loop step defaults to 20 ms. `new LoopRunner(0.010)` gives a 100 Hz loop.

## Fakes

| Fake | Created with | Behavior |
| --- | --- | --- |
| `FakeMotor` | `runner.motor("name")` | Encoder integrates commanded power over the loop step |
| `FakeMotor` | `runner.motor("name", ticksPerSecondAtFullPower)` | Same, with a set free speed |
| `FakeServo` | `runner.servo("name")` | Stores position clamped to `[0, 1]`; `commanded()` gives the scaled value |
| `FakeCRServo` | `runner.register("name", new FakeCRServo("name"))` | Stores power; `writes()` counts `setPower` calls |
| `FakeDigitalChannel` | `runner.digitalChannel("name")` | `setPressed(true)` pulls the line low |
| `FakeVoltageSensor` | `runner.voltageSensor(12.0)` | Battery voltage, counts reads |

`register(name, device)` adds any device you construct yourself.

A `FakeMotor` only advances its encoder if the runner steps it. `runner.motor(...)` arranges that. A
motor you construct directly must be passed to `runner.stepping(...)`.

### Encoder direction

`FakeMotor` integrates the commanded power and then applies direction, matching a real `DcMotorEx`. A
subsystem that calls `setDirection(REVERSE)` sees negative encoder counts for positive power, which is
what the robot does.

### Voltage sensor

`HardwareMap.voltageSensor` is a public field, not a `get()` call, so a mocked map leaves it null and
any subsystem doing voltage compensation throws. `runner.voltageSensor(volts)` installs a working
mapping.

## Injecting the clock

Classes that measure time take a clock so tests do not sleep.

```java
AtomicLong clock = new AtomicLong();
Debouncer beam = new Debouncer(0.050, Debouncer.Type.FALLING, clock::get);

assertTrue(beam.calculate(false));      // first sample starts the window
clock.addAndGet(60_000_000L);           // 60 ms in nanoseconds
assertFalse(beam.calculate(false));
```

Classes following this pattern: `Debouncer`, `Hysteresis`, `StallDetector`, `LoopTimer`, `PoseFusion`.
Each has a convenience constructor that supplies `System::nanoTime`.

`LoopRunner` advances its own clock as the loop runs, so a subsystem built with `System::nanoTime`
will not behave correctly under the runner. Pass `runner`-driven time or an `AtomicLong` you control.

## Assertions

A test should fail if the behavior it names is broken. This is easy to get wrong: if the value you
assert is also produced by a different code path, the test passes even when the mechanism is broken.

The two-phase loop is the clearest example. Checking that sense ran before act by asserting the stored
sensor value does not work, because `sense()` stores it in either order. The distinguishing value is
the output, because that is computed from the reading:

```java
motor.setEncoder(700);
runner.loop();

assertEquals(700, lift.position(), 1);        // true in both orderings
assertEquals(-1.0, motor.getPower(), 1e-9);   // only true if sense ran first
```

Some habits that keep tests honest:

- After writing a test for a bug, break the fix on purpose and confirm the test fails.
- Prefer an exact expected value over an inequality. `>= 3` passes when the answer is 4, and a
  regression that fires a command twice is exactly that kind of change.
- Assert on observable behavior, not on a value you just passed in. Re-asserting a constructor
  argument tests nothing.
- Use a real boundary. A test that never reaches a limit does not test the limit.

## Limitations

The fakes are deliberately simple. They do not model motor inertia, battery sag under load, encoder
noise, backlash, or bus timing.

`FakeMotor` stores `RunMode` but does not act on it, so a missing `RUN_WITHOUT_ENCODER` after an
encoder reset passes off the robot and stalls on it.

A passing test means the logic is right. It does not mean the mechanism works. You still have to test
on the field.
