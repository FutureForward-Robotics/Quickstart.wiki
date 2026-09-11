# New Season Checklist

Work through this when the new game is released.

## Field geometry

**1. Set the field symmetry.** Look at the field drawing and decide whether the alliance halves are a
mirror image or a rotation. Set `Field.SYMMETRY`:

```java
public static final FieldSymmetry SYMMETRY = FieldSymmetry.MIRROR_X;
```

Options are `MIRROR_X`, `MIRROR_Y`, and `ROTATIONAL`. Getting this wrong sends every blue autonomous
to the wrong place, so settle it before writing waypoints.

**2. Confirm the field width.** `Field.WIDTH_IN` is 144 for a standard field.

**3. Write the waypoints** in red coordinates, pinning blue where the field is not symmetric. See
[Autonomous and Paths](Autonomous-and-Paths).

## Drivetrain

**4. Tune Pedro Pathing** with AutoTune, on the page the Robot Controller serves at port 10158, and
paste each printed block into `Constants.java`. See [Pedro Pathing Setup](Pedro-Pathing-Setup). Do
this after the drivetrain is mechanically finished. The Foresight numbers in the template are
placeholders.

**5. Measure the starting poses.** Each autonomous passes a starting waypoint to `Robot`. Measure
where the robot actually sits against the wall.

## Camera

Skip this section if the robot has no camera.

**6. Upload the field map** and set the camera mounting offsets in the Limelight web interface.

**7. Check the axis mapping.** Run the Vision Check OpMode, park on a measured spot, and compare the
camera pose against odometry. Fix `Field.toPedro` if the axes are swapped or mirrored. Record the
result somewhere.

**8. Set the tag IDs.** Tag numbers change every season. Give them names:

```java
private static final int RED_GOAL_TAG = 24;
private static final int BLUE_GOAL_TAG = 20;
```

**9. Set `Vision.MAX_POSE_DISTANCE_IN`** from the `avgTagDist` values seen on this year's field.

## Mechanisms

**10. Write one subsystem per mechanism.** See [Writing a Subsystem](Writing-a-Subsystem).

**11. Add log signals**, particularly each target next to its measured value. See
[Run Logs](Run-Logs).

**12. Write tests** for state machines, timeouts, and anything with a sign convention. See
[Off-Robot Testing](Off-Robot-Testing).

## OpModes

**13. Update the button map** in `opmodes/teleop/DriverBindings.java`. Print it and put a copy in the
pit.

**14. Name and group the OpModes** so they sort sensibly on the Driver Station. This repository uses
`match` and `test`.

**15. Delete last season's OpModes.** An unused autonomous in the list is one somebody will select by
accident.

## Before the first competition

- [ ] Both alliances of every autonomous run on a real field
- [ ] Teleop drives the correct direction on both alliances
- [ ] Every mechanism has a manual override or a way to recover from a jam
- [ ] `./gradlew :TeamCode:test` passes
- [ ] Logs pull and plot on a laptop that has never done it before
- [ ] Someone who did not write the code can find and run each OpMode
- [ ] The button map in the pit matches the code
