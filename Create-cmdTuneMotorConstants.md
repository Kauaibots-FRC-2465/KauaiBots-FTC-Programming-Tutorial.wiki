# Override initialize()

* Add a new public Command cmdTuneMotorConstants
```
    public Command cmdTuneMotorConstants() {
        return new OverrideCommand(this) {
            
        };
    }
```

* Add a new private local double `requestedVoltage`.
* Add an `@Override` for `public void initialize()`

We're going to start our test by applying 2 volts.  That enough to guarantee we break static friction, but not very high.  Because commands can be reused, we need to reset all the variables to their starting values inside of initialize().

* Inside initiailize(), set requestedvoltage to 2
* Set the class's `motorVoltageSupplier` member to a lambda that returns `requestedVoltage`.

As soon as `initialize()` runs, the flywheel will spin up.

# Override execute()

Now we need to collect data and increase the voltage in `execute`.

* Add an `@Override` for `public void execute()`

We need to know when the flywheel becomes stable before we take a velocity reading.  Velocity readings are naturally a bit noisy, but as the wheel spins up, the velocity will constantly increase.  Once the flywheel reaches full speed, velocity readings will start to bounce around their average value.  We can know that the flywheel is stable simply by watching for the velocity to drop, counting how many times we see it happen, and assuming we are stable once we've seen the velocity drop enough times.  It's necessary to see several velocity drops so we don't accidentally trigger on noise right when the motor starts or when it is almost, but not quite, at equilibrium.  To do this, we'll need variables for holding a counter, a constant to compare it to, and the last velocity of the motor.

* Add to the anonymous class the private member variables `double lastRPM` and `final int TUNING_STABILITY_REQUIREMENT = 10`
* Add to the `FlywheelSubsystem` class the private member variable `int stabilityCount = 0` under `// Behavior Monitoring` 
  This is so we can monitor it from outside the command.  Other commands will need to use it anyway.

Go back to initialize() and

* Reset `lastRPM = 0` and `stabilityCount = 0` in `initialize()`

Go back to the execute() override and

* Add a new local `private double currentRPM` as set it equal to the currentRPM.  (Remember the helper function we wrote?)
* Increment `stabilityCount` if `currentRPM` is less `lastRPM`.
* set `lastRPM` to `currentRPM` for the next time through the loop

`stabilityCount` will now keep rising every time we see a higher velocity reading followed by a lower velocity reading.  We won't be stable until we've reached our counting threshold, so...

* Add a check that returns from the method if `stabilityCount` is less than the `TUNING_STABILITY_REQUIREMENT`

Returning here helps keep out code less complicated.  We could have turned the logic around and put everything else inside an if{} block, but this way we have one fewer block levels to deal with.  Next, we need a similar count to keep track of how many velocity measurements we have taken.

* Add to the anonymous class the private member variables `int measurementCount` and `double velocitySum` and a `private final int SAMPLES_TO_AVERAGE = 200`
* Set `measurementCount` and `totalRPM` to 0 in `initialize()`
* In execute, now that we are stable, increase `totalRPM` by `currentRPM`
* Increment `measurementCount`
* Add an `if` statement that returns from the method if `measurementCount` is less than `SAMPLES_TO_AVERAGE`

At this point in the code, we have stabilized, and collected SAMPLES_TO_AVERAGE samples in totalRPM.  We just need add the datapoint into our linear regression object... which we don't have yet.  Go back to the anonymous class member varaiale list and add...

```
            private final SimpleRegression regression = new SimpleRegression();
```
Remember, we need to reset every variable in initialize(), so...

* In initialize(), add `regression.clear();`

This will reset the regression object each time the command is run.

* Back in execute(), add
```
                regression.addData(totalRPM / measurementCount, requestedVoltage);
```
This adds the average RPM to the x-axis, and the voltage we used on the y-axis.
* Reset `stabilityCount`, `measurementCount`, and `totalRPM` all to `0`.
* Increase `requestedVoltage` by 1d.

Now we've reset all the counters and made the flywheel spin faster.  At this point, we'll have to go through the stability and sum process again, then we'll add another data point, and keep repeating.

Think about what we've done so far and see if predict how we'll stop this process and get a final result.

# Override isFinished()

* Add an `@Override` for `public boolean isFinished()`

We can end the data collection process when the voltage has risen high enough.  Once the voltage is over 10, we should stop.

* Add a return that is true if requestedVoltage is over 10.

We are ready to print our results.

# Override onEnd(interrupted)

* Add an `@Override` for `void end (boolean interrupted)`
* Print the results.  Write:
```
                Log.i("FTC20311", "detected kS = " + regression.getIntercept());
                Log.i("FTC20311", "detected kV = " + regression.getSlope());
```
`Log` is the Java class that sends text to the Android log.  The letter that comes after tells you what kind of message it is.
* `.i` means **info**
* `.w` means **warning**
* `.e` means **error**
* `.d` means **debug**
* `.v` means **verbose**
* `.wtf` is only use for errors that are really bad and should never, ever, happen.

For now, [compare your code to mine.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/22-Create-cmdTuneMotorConstants/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java)