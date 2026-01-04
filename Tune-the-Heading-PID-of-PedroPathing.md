Tune the gain scheduled [Heading PID](https://pedropathing.com/docs/pathing/tuning/pids/heading) with a deadband in the same way we tuned the translation PID.  Remember the angle is in radians, not degrees.  How small can you make the deadband and still eliminate most jitter?

Remember to add the PID constants to the Constants.java file.  Since the instructions didn't say to do so, also add

```
     .headingPIDFSwitch(<whatever you set in the tuner>)
```

to the followerConstants variable.  Then do a full deploy of the code to ensure the heading PID settings are stored in the robot.

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/7-Tune-the-Heading-PID-of-PedroPathing/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)