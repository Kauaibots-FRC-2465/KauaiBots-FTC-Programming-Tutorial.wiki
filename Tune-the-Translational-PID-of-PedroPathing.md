Now that you have an understanding of how to tune a Position PID using only P and D, it's time to tune PedroPathing.  The first PID we will tune is for translation --- the ability to move left and right ("strafing").

PedroPathing works by calculating where it thinks the robot **should be** and then using a PID to push the robot toward that position.  The Translational PID uses the strafing position the robot should have as the set point, and the strafing position it actually has as the process variable.  By adjusting the P and D terms of the PID, your goal is to make the robot correct its strafing position as quickly and accurately as possible.

There are two major differences you will encounter while tuning this PID vs the example PID you tuned previously.

The first is that the PIDs used in PedroPathing have an F term that didn't exist in the demo you just completed.  This F term adds a fixed amount of voltage to the motor, multiplied by -1 if the error is negative, in order to overcome friction in the motor.  If the robot only needs to move a short distance, the P value alone may not be enough to overcome friction in the motor and start the robot moving.  The F term lets us overcome this.  You want F to be just big enough that the robot almost starts moving, but doesn't actually start moving, with all other constants set to 0.  Tune this before you tune anything else.

The second difference is that PedroPathing supports **dual PIDs**.  The main PID is active when the robot farther from the set point, and the secondary PID is active when the robot gets closer to the set point.  You can set the distance at which this switch takes place.

Follow the instructions for tuning the [Translation PID](https://pedropathing.com/docs/pathing/tuning/pids/translational#update-tuned-values-into-your-code), except also tune and, also to followerConstants, add:

     .translationalPIDFSwitch(/*at what distance to switch to the secondary PID*/)

HINTS:


