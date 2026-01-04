PedroPathing's drive PID works very differently from nearly every other PID.  It assumes the robot will coast to rest with 0v applied to the motor and then adjusts the robot's speed if it doesn't match the calculated acceleration from this assumption.  The nature of the way this PID works combined with the fact that there's so little friction when rolling forward or backward means there's almost no point in trying to implement a deadband.  You'll get excellent results just tuning it normally.  Tune the robot so it doesn't skid when it stops, because skidding causes it to be thrown off laterally and heading wise.

# Tune the Drive PID
Tune the [Drive PID](https://pedropathing.com/docs/pathing/tuning/pids/drive) by adjusting P only.  Don't try to adjust the Kalman filter or brake settings.  Set D to 0.  Note that the name of the class is `FilteredPIDFCoefficients`, but the constructor actually takes PIDTF, in that order, where the inserted T controls how velocity is computed for controlling D.

Remember to add the PID constants to the Constants.java file.  Then do a full deploy of the code to ensure the drive PID settings are stored in the robot.

When you are done, [compare your results here.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/8-Tune-the-Drive-PID-of-PedroPathing/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing/Constants.java)
