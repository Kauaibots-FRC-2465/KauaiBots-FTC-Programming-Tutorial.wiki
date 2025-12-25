We'll need to add a new command to the subsystem to achieve the goal.  In order to be "driver centric", we need to figure out what direction is forward from the player's point of view, add use that for the forward direction instead of the field offset.

# Create a driver centric command
## Create a variable to hold the driver's pose
In order to know which way is forward from the driver, we first have to know where the driver is standing.  We'll default to saying we are at the origin.  Just below the last command and before the closing brace of the `Class` add:
```
    private Pose driverPose= new Pose (0, 0);
```

## Create a command to set the driver's pose
We'll want to be able to set the driver's pose.  At a minimum, we'd need to say where we stand when we're on the red side, and where we are when we're on the blue side. Write:
```
    /** Create command to set the location where the driver stands while driving the robot.
     * @return An {@link InstantCommand}
     */
    public Command cmdSetDriverPose(Pose driverPose) {
        return new InstantCommand( ()-> this.driverPose=driverPose);
    }
```

* Now copy the entire `cmdDriveFieldOriented` command, along with the documentation, and paste it below the command we just wrote.
* Edit the name of the method to be `cmdDriveDriverCentric`
* Replace the lambda (`() -> `...) with:
```
                () -> {
                    float driverForward = (float) Math.atan2(
                            follower.getPose().getY()- driverPose.getY(),
                            follower.getPose().getX()- driverPose.getX()
                    );
                    this.subDriveRobot(forward.get(), strafe.get(), turn.get(), driverForward, withBraking);
                },
```
We are using arctan to get the angle between us and the robot.  `atan2` is a version of arctan that takes two values instead of one, and it allows the computer to figure out by itself which quadrant the point is in so it can return values over the entire circle.  If we used `atan` instead, we'd have to figure out what quadrant we were in ourselves.  We also need to replace `fieldForwardRadians` with `driverForwardRadians`.

In order for this to work, we need to start the robot in a known location.  Let's write a new constructor that can handle starting poses.  Below the original PedroPathingSubsystem constructor at the top, write:
```
    public PedroPathingSubsystem(final HardwareMap hardwareMap, Pose startingPose) {
        follower = Constants.createFollower(hardwareMap);
        follower.setStartingPose(startingPose);
    }

```
This is almost identical to the original constructor, except that we also accept a starting pose and set it in the follower.

# Modify DecodeTeleop to optionally use DriverOriented drive
## Set the driver pose
For driver-centric to work, we have to tell the commmand where we are standing.  Let's create two commands, one for when we are on the red side, and one for when we are on the blue side.  For now, we'll just assume we're on the red side.
* Just below the line `pps.cmdSetFieldForwardDirection(0).schedule();` Write:
```
        Command driverPoseRed = pps.cmdSetDriverPose(new Pose(  0-12, 24));
        Command driverPoseBlue = pps.cmdSetDriverPose(new Pose(144+12, 24));
        driverPoseRed.schedule();
```
## Assign circle/B to put us in driver-centric mode
We need a variable to hold the new `GamepadButton` reference. 
* After `private GamepadButton reorientButton` add `, driverCentricButton` just before the `;`
Now we need to make a new `GamepadButton` object store a reference to it.
* Under `reorientButton = new GamepadButton(driverGamepad, GamepadKeys.Button.Y);` write:
```
driverCentricButton = new GamepadButton(driverGamepad, GamepadKeys.Button.B);
```
Finally, we need to say when to use the command
* After the line `reorientButton.whenPressed(pps.cmdSetFieldForwardDirection());` write:
```
        driverCentricButton.whenPressed(
                pps.cmdDriveDriverCentric(
                    () -> -gamepad1.left_stick_y,
                    () -> -gamepad1.left_stick_x,
                    () -> -gamepad1.right_stick_x,
                    true));
```

# Modify the creation of ppd to include the robot starting pose.
Change the line `pps = new PedroPathingSubsystem(hardwareMap);` to read:
```
   pps = new PedroPathingSubsystem(hardwareMap, new Pose(  0, 24));
```
This starting pose is just in front of the Red driver, so when you start the OpMode later.
# Try driving with the new mode
* Deploy the robot code
* The pose we used is just in front of the Red driver, so put the robot directly in front of you and facing away before you press start.
* Try driving it all the way around yourself!
 
[My file for comparison.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/16-Add-a-feature-Recorient-the-robot-when-you-press-triangle/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTeleop.java)