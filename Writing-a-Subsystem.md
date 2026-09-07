# Writing a Subsystem

The steps below build one mechanism: a lift with a position loop, a limit switch, and stall
detection. Every step compiles and is tested off-robot.

## The mechanism

A lift driven by one motor. It has an encoder, a limit switch at the bottom, and it should stop
driving if it jams.

## Step 1: the class

```java
package org.firstinspires.ftc.teamcode.subsystems;

import com.qualcomm.robotcore.hardware.DcMotorEx;
import com.qualcomm.robotcore.hardware.DigitalChannel;
import com.qualcomm.robotcore.hardware.HardwareMap;

public class Lift extends ForwardSubsystem {

    private final DcMotorEx motor;
    private final DigitalChannel limit;

    private double position;
    private boolean atBottom;
    private double target;

    public Lift(HardwareMap hardwareMap) {
        motor = hardwareMap.get(DcMotorEx.class, "lift");
        limit = hardwareMap.get(DigitalChannel.class, "liftLimit");
        limit.setMode(DigitalChannel.Mode.INPUT);
    }

    @Override
    public void sense() {
        position = motor.getCurrentPosition();
        atBottom = !limit.getState();
    }

    @Override
    public void act() {
        motor.setPower(0);
    }
}
```

Names passed to `hardwareMap.get` must match the robot configuration on the Driver Station exactly.

The limit switch is inverted because a switch wired to a digital port reads low when pressed.

`act()` writes zero for now, so the mechanism is safe before the control loop exists.

## Step 2: the control loop

```java
    public static final double KP = 0.002;
    public static final double TOLERANCE_TICKS = 20;

    @Override
    public void act() {
        if (atBottom && target <= position) {
            motor.setPower(0);
            return;
        }
        double error = target - position;
        motor.setPower(Math.max(-1, Math.min(1, KP * error)));
    }

    public boolean atTarget() {
        return Math.abs(target - position) < TOLERANCE_TICKS;
    }

    public double position() {
        return position;
    }
```

The limit switch check changes an output, so it goes in `act()`.

## Step 2b: write only when it matters

A write to the hub costs about 2.5 ms, measured by timing each subsystem's act phase. A motor power
that comes out of a control loop is almost never bit identical to the last one, so writing on `!=`
means writing every loop:

```java
if (BusWrites.worthMotor(power, lastWritten)) {
    motor.setPower(power);
    lastWritten = power;
}
```

`BusWrites.worthServo` covers servo positions. Both treat NaN as worth writing, so the first write
always happens and a broken control loop reaches the hardware rather than being swallowed.

On one robot this took the act phase from 12.7 ms to 1.1 ms across four mechanisms, taking the loop
from 32 Hz to 57 Hz.

## Step 3: a command

Command factories are methods on the subsystem. This keeps the requirement and the behavior together.

```java
    public Command to(double ticks) {
        return new FunctionalCommand(
                () -> target = ticks,   // initialize
                () -> {},               // execute
                interrupted -> {},      // end
                this::atTarget,         // isFinished
                this);                  // requirements
    }
```

Passing `this` as the requirement means the scheduler will not run two lift commands at once.

## Step 4: the first test

```java
package org.firstinspires.ftc.teamcode.subsystems;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

import org.firstinspires.ftc.teamcode.fakes.LoopRunner;
import org.firstinspires.ftc.teamcode.fakes.RobotTest;
import org.junit.jupiter.api.Test;

@RobotTest
class LiftTest {

    @Test
    void raisesToTheCommandedPosition(LoopRunner runner) {
        runner.motor("lift");
        runner.digitalChannel("liftLimit");
        Lift lift = new Lift(runner.hardwareMap());

        lift.to(1500).schedule();
        int loops = runner.until(lift::atTarget, 500);

        assertEquals(1500, lift.position(), Lift.TOLERANCE_TICKS);
        assertTrue(loops > 1, "must take real time, not arrive instantly");
    }
}
```

Run it:

```
./gradlew :TeamCode:testDebugUnitTest --tests '*LiftTest*'
```

## Step 5: test the limit switch

```java
    @Test
    void doesNotDriveDownWhileTheLimitIsPressed(LoopRunner runner) {
        FakeMotor motor = runner.motor("lift");
        FakeDigitalChannel limit = runner.digitalChannel("liftLimit");
        Lift lift = new Lift(runner.hardwareMap());

        limit.setPressed(true);
        lift.to(-500).schedule();
        runner.loops(5);

        assertEquals(0.0, motor.getPower(), 1e-9);
    }
```

This test would pass by accident if the lift never moved at all, so keep the first test as well. The
pair covers both directions.

## Step 6: stall detection

`StallDetector` reports a jam when current stays above a threshold for a period. It takes a clock, so
the test controls time.

```java
    private final StallDetector stall;

    public Lift(HardwareMap hardwareMap) {
        this(hardwareMap, System::nanoTime);
    }

    public Lift(HardwareMap hardwareMap, LongSupplier nanos) {
        motor = hardwareMap.get(DcMotorEx.class, "lift");
        limit = hardwareMap.get(DigitalChannel.class, "liftLimit");
        limit.setMode(DigitalChannel.Mode.INPUT);
        stall = new StallDetector(() -> motor.getCurrent(CurrentUnit.AMPS), 5.0, 0.25, nanos);
    }
```

The two-constructor pattern keeps robot code short while letting tests inject a clock. Every class in
`util/` that measures time follows it.

## Step 7: log signals

```java
    @Override
    public void logSignals(RunLog log) {
        log.addSignal("lift.position", () -> position);
        log.addSignal("lift.target", () -> target);
        log.addFlag("lift.atBottom", () -> atBottom);
        log.addFlag("lift.atTarget", this::atTarget);
    }
```

A target next to its measured value is the most useful pair to record, because it shows whether the
mechanism is following its command.

Read fields that `sense()` already stored. Do not read hardware inside a supplier.

## Step 8: add it to the robot

```java
public final class Robot {

    public final Alliance alliance;
    public final Drive drive;
    public final Lift lift;

    public Robot(HardwareMap hardwareMap, Alliance alliance) {
        this.alliance = alliance;
        this.drive = new Drive(hardwareMap);
        this.lift = new Lift(hardwareMap);
    }
}
```

Then bind it in `DriverBindings`:

```java
operator.getGamepadButton(GamepadKeys.Button.Y).whenPressed(robot.lift.to(1500));
operator.getGamepadButton(GamepadKeys.Button.A).whenPressed(robot.lift.to(0));
```

## Checklist

- [ ] `sense()` reads and stores; it writes no outputs
- [ ] `act()` writes outputs; it reads no hardware
- [ ] Hardware names match the robot configuration
- [ ] Command factories pass `this` as a requirement
- [ ] Anything timed takes a clock parameter
- [ ] Signals registered in `logSignals`
- [ ] Tests pass, and each one fails when you break what it tests
