Now that you have an understanding of how to tune a Position PID using only P and D, it's time to tune PedroPathing.  The first PID we will tune is for translation --- the ability to move left and right ("strafing").  PedroPathing works by calculating where it thinks the robot **should be** and then using a PID to push the robot toward that position.

The Translational PID uses the strafing position the robot should have as the set point, and the strafing position it actually has as the process variable.  By adjusting the P and D terms of the PID, your goal is to make the robot correct its strafing position as quickly as possible.

The PID used in PedroPathing has an F term that didn't exist in the demo you just completed.  This F term adds a fixed amount of voltage to the motor, multiplied by -1 if the error is negative, in order to overcome friction in the motor.  If the robot only needs to move a short distance, the P value alone may not be enough to overcome friction in the motor and start the robot moving.

