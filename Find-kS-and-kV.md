(24.1)  Find kS and kV

========================================================================================================== PRIOR CODE

============================================================================================================== LESSON
* Start up the robot.
* Connect by wifi and make sure ADB is running.
* Deploy the code.
* Run the `DecodeTuning` OpMode.
* Start logcat in Android Studio.  Filter on `FTC20311`.
* Make sure the robot is safe to run, and press _CROSS_ to run `cmdFindMotorConstants`.
As the motor spins up, you should see data printed on the screen.  When the process finishes, you should see kS and kV printed out.  Copy those numbers into `FlywheelSubsystem.java`.  Your numbers should be similar to mine:

```
    private double kS = 0.48;
    private double kV = 0.00252;
```

====================================================================================================== RESULTING CODE


