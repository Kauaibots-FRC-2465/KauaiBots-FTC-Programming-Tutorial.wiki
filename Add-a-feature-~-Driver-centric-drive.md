We'll need to add a new command to the subsystem to achieve the goal.  In order to be "driver centric", we need to figure out what direction is forward from the player's point of view, add use that for the forward direction instead of the field offset.

# Create a driver centric command
## Create a variable to hold the driver's pose
In order to know which way is forward from the driver, we first have to know where the driver is standing.  For now, we'll just say we're standing at the origin, which is the same place the robot starts.  Just below the last command and before the closing brace of the `Class` add:
```
    private Pose driverPose= new Pose (0, 0);
```

* Copy the entire `cmdDriveFieldOriented` command, along with the documentation, and paste it below the `driverPose` declaration.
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

In order for this to work, we need to start the robot in a known location.  Let's update the constructor
 
[My file for comparison.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/16-Add-a-feature-Recorient-the-robot-when-you-press-triangle/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTeleop.java)