We need to make changes to both the subsystem and OpMode to introduce this new feature.  We'll start with changes to the subsystem.

# Modify PedroPathingSubsystem.java

## Add a pose for the driver
Our goal is to have "forward" on the controller drive the robot directly away from the driver at all times, no matter where the robot is. To do that, we need to know where the driver is standing so we can compare it to where the robot currently is.  We'll give it a default value of (0, 0).
* Just below `private boolean teleopActive = false, teleopBraking = true;` write:
```
    private Pose driverPose = new Pose(0, 0);
```

## Add a new constructor that can set the initial Pose of the robot.
Next, we need to know where the robot is.  Up until now, we've just let the robot start at (0, 0), but for this to work, we'll have to tell the system exactly where the robot starts out at.
* Below the previous public PedroPathingSubsystem... constructor, add a new constructor:
```
    public PedroPathingSubsystem(final HardwareMap hardwareMap, Pose startingPose) {
        follower = Constants.createFollower(hardwareMap);
        follower.setStartingPose(startingPose);
    }
```
This is mostly identical to our previous constructor, except we accept the starting pose from the user and use it to set the starting pose of the follower.

## Add a command to set the driver's pose
Although we defaulted the driver's pose to (0, 0), that's not where the driver will really stand.  Where the driver stands depends on whether they are on the red or blue side of the game, and some games might even have different standing positions from normal.

* Below the cmdGoFieldOriented command we wrote earlier, add:
```
    /** Create command to set the location where the driver stands while driving the robot.
     * @return An {@link InstantCommand}
     */
    public Command cmdSetDriverPose(Pose driverPose) {
        return new InstantCommand( ()-> this.driverPose=driverPose);
    }
```
This is a simple InstantCommand that simply records the passed in `driverPose`.

## Add a command to do driver-centric driving
Finally, we are at the core of our feature.  Below the prior command, add:
```
    /** Create command to initiate driver-centric driving.
     * @param forward     Supplier for the backward/forward driving power [-1.0, 1.0].
     * @param strafe      Supplier for the right/left strafing power [-1.0, 1.0].
     * @param turn        Supplier for the cw/ccw rotational power [-1.0, 1.0].
     * @param withBraking If true, the robot will use active braking when inputs are neutral.
     * @return An interruptible {@link RunCommand}
     */
    public Command cmdGoDriverCentric(Supplier<Float> forward, Supplier<Float> strafe,
                                      Supplier<Float> turn, boolean withBraking) {
        return new RunCommand(
                () -> {
                    float driverForward = (float) Math.atan2(
                            follower.getPose().getY()- driverPose.getY(),
                            follower.getPose().getX()- driverPose.getX()
                    );
                    this.subDriveRobot(forward.get(), strafe.get(), turn.get(), driverForward, withBraking);
                },
                this // Require this subsystem to run this command
        );
    }
```
Note this command is also very similar to our previous driving command, except we are calculating which direction is forward using `atan2`.  `atan2` is a version of arctan that takes two values instead of one, and it allows the computer to figure out by itself which quadrant the point is in so it can return values over the entire circle.  The first parameter is **y**, and the second parameter is **x**, which is backwards from what you were probably expecting.  If we were to use `atan` instead, we'd have to figure out what quadrant we were in ourselves.  Finally, we pass `driverForward` into `subDriveRobot` instead of `fieldForwardRadians`.

# Modify DecodeTeleop.java to use cmdGoDriverCentric
## Add a new `GamepadButton` for the driver centric mode
* Change the line `private GamepadButton reorientButton;` to be:
```
    private GamepadButton reorientButton, driverCentricButton;
```
We can create multiple variables of the same type on the same line, if we want to.

## Set the robot pose
We're going to assume that we are playing _red_ and that the robot is starting out just in front of us, pointing away from us.  We're making that choice so that when you test the code, you can just put the robot in front of you, facing away, and it will work.  Of course, for the competition that won't work, but for now, it's fine.

* Replace the old `pps = new PedroPathingSubsystem(hardwareMap);` with:
```
        pps = new PedroPathingSubsystem(hardwareMap, new Pose(0+17.2/2, 24, 0));
```
The 17.2 represents the length of the robot.  The center of the robot is where the Pose is located.  We want it on the edge of the field in the x direction, and sitting on top of the first tile junction in the y direction.  The heading is in radians, and in PedroPathing, 0 radians points in the +x direction which runs from the red player station to the blue player station (in Decode, anyway.)

## Bind the new button
* Just below the `reorientButton =` line, write:
```
        driverCentricButton = new GamepadButton(driverGamepad, GamepadKeys.Button.CIRCLE); // aka B
```
Here we are simply creating a GamepadButton for the driver's circle/B button and giving it the name `driverCentricButton`.

## Add an instance of cmdGoDriverCentric
* Just below the `Command goFieldOriented =` we wrote last time, write:
```
        Command goDriverCentric = pps.cmdGoDriverCentric(fwdSupplier, strafeSupplier, turnSupplier, true);
```
which mirrors the goFieldOriented command.

## Create commands to set the driver position to the red and blue driving positions
* Just below that, write:
```
        Command driverPlaysRed = pps.cmdSetDriverPose(new Pose(  0-12, 24));
        Command driverPlaysBlue = pps.cmdSetDriverPose(new Pose(144+12, 24));
```
All we're doing is creating two commands to set the driver pose, one for the red side, one for the blue. 

## Make us be the red driver
* Right after `pps.setDefaultCommand(goFieldOriented);` write:
```
        driverPlaysRed.schedule();
```
Now we're standing in the red driving position.

## Modify the reorientButton binding so we can get back to field-oriented drive.
Once we switch to driver-centric mode, the field-oriented command will be canceled.  If we want to get back to it, we'll have to have a button for it.  We'll modify the reorient button so that it takes us back to field-oriented mode at the same time it reorients.
* Replace the line `reorientButton.whenPressed(reorient);` with:
```
        reorientButton.whenPressed(reorient).whenPressed(goFieldOriented);
```
These operations are **chained**.  That is, each method returns the same object it was called upon.  (It returns `this`.)  Not all API methods support chaining, but these methods do.  Every call to whenPressed adds another action.  You cannot remove actions.  This causes both commands to fire, not just one.

## A note on .andThen for those of you who know about that
It turns out we can chain commands together.  You might be tempted to write... `Command reorient = pps.cmdSetFieldForwardDirection().andThen(pps.cmdGoFieldOriented(...));` but this won't work.  The reason it won't work is that `cmdGoFieldOriented` never ends unless it is interrupted.  And because reorient contains `cmdGoFieldOriented`, that means reorient would never end.  And commands cannot interrupt themselves, so reorient couldn't run again because it would already be running.  Adding `.whenPressed(goFieldOriented)` causes both commands to be scheduled separately when the button is pressed: `reorient` is instant, and runs again, and `goFieldOriented` only runs if it wasn't already running.

## Bind goDriverCentric to driverCentricButton
After `reorientButton.whenPressed(reorient).whenPressed(goFieldOriented);`, write:
```
        driverCentricButton.whenPressed(goDriverCentric);
```

# Test the code
Put the robot directly in front of you, facing away from you.  Press `PLAY` on the Driver Hub, then press Circle/B on the controller.  Drive forward a bit, then try driving all the way around yourself by holding the joystick to the right!  This driving mode works best if you continuously turn your body toward the robot as you are driving.

My [PedroPathingSubsystem.java](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/17-add-feature-driver-centric/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/PedroPathingSubsystem.java)

My [DecodeTeleop.java](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/17-add-feature-driver-centric/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTeleop.java)
