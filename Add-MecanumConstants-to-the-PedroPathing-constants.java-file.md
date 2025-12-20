PedroPathing must be set up for your specific robot before it can be used.  The information PedroPathing needs all goes into a single file.

Open `TeamCode\java\org.firstinspires.ftc.teamcode\pedroPathing\Constants.java` in Android Studio and, except for the change the motor names as shown below, follow the instructions at https://[pedropathing.com/docs/pathing/tuning/setup](https://pedropathing.com/docs/pathing/tuning/setup)
* Change the motor names to match what we used in the Robot Configuration we created earlier
  * "rf" -> "rightFront"
  * "rr" -> "rightBack"
  * "lr" -> "leftBack"
  * "lf" -> "leftFront
* `MecanumConstants` will be in red because it has not yet **imported** into our file.  Hover over `MecanumConstants` for a moment with the mouse, and a message should pop up with the error, "Cannot resolve symbol **MechanumConstants**, with the blue text `Import class` below.  Click `Import class`, and Android Studio will automatically modify your code by adding an import command at the top of your file needed to import the class.
* Import DcMotorSimple the same way.

In PedroPathing...
* follower is the object responsible for deciding how much power to send to each drive motor to follow a path or stay at a point.  It uses...
  * `pathConstraints` to decide when each (single segment) path in a (multi-segment) pathchain should be considered complete before moving on to the next path
  * `driveConstants` tells the follower what motors it should be controlling.
  * `followerConstants` gives the follower extra information it needs for the physics calculations it performs

Check:
* Did you stand on a scale to measure the mass of the robot in kg and enter it?
* Did you set the motor names correctly?

Your file should look something like this:


