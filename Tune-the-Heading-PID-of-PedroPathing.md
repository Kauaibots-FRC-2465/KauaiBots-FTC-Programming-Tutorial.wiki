Tune the gain scheduled [Heading PID](https://pedropathing.com/docs/pathing/tuning/pids/heading) with a deadband in the same way we tuned the translation PID.  Remember the angle is in radians, not degrees.

Add to followerConstants:

     .headingPIDFSwitch(/*radians from setpoint at which to switch to the secondary PID*/)

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/7-Tune-the-Heading-PID-of-PedroPathing/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)

