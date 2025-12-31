At this point our FlywheelSubsystem is already good enough to use in a real robot.  It can:
* Hold a requested RPM using feedforward + PID
* Detect stability
* Detect a launch event
* Stream telemetry for tuning

But there's one more behavior that's important to have: **unjamming**.

We already detect jams using `isJammed`, but we don't have any way to respond to it.  A simple and effective response is to _reverse_ the flywheel briefly to spit the ball back out, spin forward again, and repeat until the jam clears.  We're going to add a command that wiggles the flywheel back and forth by flipping the direction every N seconds.

* Add a new `Command cmdUnjam(double power, double secondsPerReversal)`

Our command will take a _power_, not a _voltage_, because that's what most people are familiar with using.  To convert to voltage, we'll just multiply the power by 12.  We'll need this to be an OverrideCommand(this) because we'll need some new variables in the anonymous class.  Don't forget this class needs to require the subsystem because it makes the motor change behavior.

* In the OverrideCommand(this) anonymous class, add a `private ElapsedTime elapsedTime = new ElapsedTime();` and a `private double unjamVoltage`.
We need a timer object, so add this import near the top of the file:

ElapsedTime is a Java class that acts like a stopwatch.  We can `.reset()` and get how much time has elapsed in numerous different units of time.

* Override initialize.
* Inside of initialize, reset `elapsedTime`.
* Then, set unjamVoltage equal to -power * 12.  (Note the negative: we want to start in reverse.)
* Set stableRPMSupplier equal to stop.  We aren't trying to target a specific rpm.
* Set `motorVoltageSupplier` equal to a lambda with a code body block, and inside the block write:

```
                    if (elapsedTime.seconds() >= secondsPerReversal) {
                        elapsedTime.reset();
                        unjamVoltage *= -1;
                    }
                    return unjamVoltage;
```

Check [your code against mine](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/30-Write-cmdUnjam/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTuning.java) and take a deep breath... we're done with the flywheel subsystem!