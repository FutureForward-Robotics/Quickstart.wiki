# Commands

Commands come from SolversLib, a maintained fork of FTCLib. The package is
`com.seattlesolvers.solverslib`. Class and method names match FTCLib, so FTCLib documentation and
examples apply.

> **Warning**
> Do not add FTCLib alongside SolversLib. The class names are identical and the build will resolve
> them unpredictably.

## The scheduler

`CommandScheduler` runs once per loop, between the sense and act phases. Each run it:

1. Polls every button binding and schedules any command whose condition became true.
2. Runs `execute()` on every scheduled command.
3. Calls `end()` on any command whose `isFinished()` returned true.
4. Schedules the default command of any subsystem with no command currently running.

`ForwardOpMode` calls it for you. You never call `run()` on the scheduler yourself.

## Requirements

A command declares the subsystems it controls. The scheduler guarantees that only one command
controlling a given subsystem runs at a time.

```java
public Command to(double ticks) {
    return new FunctionalCommand(
            () -> target = ticks,
            () -> {},
            interrupted -> {},
            this::atTarget,
            this);              // this subsystem is required
}
```

When a new command requires a subsystem that is already claimed, the scheduler cancels the running
command first, calling its `end(true)`. The new command then starts.

A command that requires nothing never preempts anything. That is the right choice for a command that
only nudges a value, such as a trim adjustment.

## Default commands

A default command runs whenever nothing else has claimed its subsystem. Driver control is the usual
case:

```java
robot.drive.setDefaultCommand(
        robot.drive.teleop(
                driver::getLeftY,
                () -> -driver.getLeftX(),
                () -> -driver.getRightX()));
```

When a path-following command is scheduled, it takes the drivetrain and the teleop command stops. When
the path finishes, the scheduler restores the teleop command on the next loop.

> **Warning**
> Set default commands after constructing every subsystem. `CommandScheduler.reset()` clears them, and
> constructing a subsystem does not, but rebuilding a subsystem after setting a default leaves it
> without one.

## Command factories

Write command factories as methods on the subsystem that owns the hardware:

```java
public Command intakeWhileHeld() {
    return new FunctionalCommand(
            this::intake,
            () -> {},
            interrupted -> stop(),
            () -> false,
            this);
}
```

This keeps the requirement next to the behavior, and means bindings read as one line.

## Bindings

Bind in `configure()`, through `DriverBindings`:

| Binding | Behavior |
| --- | --- |
| `whenPressed(cmd)` | Schedules once on the rising edge |
| `whenReleased(cmd)` | Schedules once on the falling edge |
| `whileHeld(cmd)` | Reschedules the command continuously while held, cancels on release |
| `whenHeld(cmd)` | Schedules once on press, cancels on release |
| `toggleWhenPressed(cmd)` | Alternates scheduling and cancelling |

```java
driver.getGamepadButton(GamepadKeys.Button.LEFT_BUMPER)
        .whenHeld(robot.drive.assist(Assists.speedCap(0.35)));

new Trigger(() -> driver.getTrigger(GamepadKeys.Trigger.RIGHT_TRIGGER) > 0.5)
        .whenActive(robot.shooter.fire());
```

## Groups

| Group | Behavior |
| --- | --- |
| `SequentialCommandGroup` | Runs commands one after another |
| `ParallelCommandGroup` | Runs all, finishes when all finish |
| `ParallelRaceGroup` | Runs all, finishes when the first finishes |
| `ParallelDeadlineGroup` | Runs all, finishes when the first argument finishes |

```java
new SequentialCommandGroup(
        robot.drive.follow(route.lineTo(Waypoints.SCORE)),
        robot.lift.to(1500),
        robot.claw.open());
```

> **Warning**
> A command instance placed in a group cannot also be scheduled on its own. SolversLib records grouped
> commands in a static set and throws if you try. Build a new instance from the factory instead of
> reusing one.

## Timeouts

Any command that waits on hardware should have a timeout, so a jam does not stall an autonomous
routine.

```java
robot.drive.follow(path, 1.0, 3000);            // built-in timeout, milliseconds
robot.lift.to(1500).withTimeout(2000);          // decorator
new WaitUntilCommand(robot.indexer::isFull).withTimeout(1800);
```

`Drive.follow` and `Drive.turnTo` carry default timeouts, since a path that never reports finished
would otherwise hold the drivetrain forever.

## Patterns to avoid

**Reading hardware in a command.** Commands set targets. Subsystems read sensors in `sense()` and act
on them in `act()`. A command that reads a sensor gets a value from the current loop's snapshot, which
works, but it splits the mechanism's logic across two files.

**A command that does the control loop.** If a command computes motor power every `execute()`, the
mechanism stops working the moment no command is scheduled. Put the loop in `act()` and let commands
set the target.

**Reusing a command instance.** Call the factory each time. Instances hold state.
