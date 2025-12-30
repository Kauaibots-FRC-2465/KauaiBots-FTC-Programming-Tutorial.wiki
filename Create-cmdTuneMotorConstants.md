* Add a new public Command cmdFindMotorConstants
```
    public Command cmdFindMotorConstants() {
        return new OverrideCommand(this) {
            
        };
    }
```

* Add a new private member double inside the anonymous class named `requestedVoltage`.
* Add an `@Override` for `public void initialize()`

We're going to start our test by applying 2 volts.  That enough to guarantee we break static friction, but not very high.  Because commands can be reused, we need to reset all the variables to their starting values inside of initialize().

* Inside initialize(), set requestedVoltage to `2d`.
* Set the class's `stableRPMSupplier` member to `stop`.  We don't even know what RPM we will be spinning at.
* Set the class's `motorVoltageSupplier` member to a lambda that returns `requestedVoltage`.

As soon as `initialize()` runs, the flywheel will spin up.

# Override execute()

Now we need to collect data and increase the voltage in `execute`.

* Add an `@Override` for `public void execute()`

We need to know when the flywheel becomes stable before we take a velocity reading.  Velocity readings are naturally a bit noisy, but as the wheel spins up, the velocity will constantly increase.  Once the flywheel reaches full speed, velocity readings will start to bounce around their average value.  We can know that the flywheel is stable simply by watching for the velocity to drop, counting how many times we see the measured RPM peak, and assuming we are stable once we've seen the enough velocity peaks.  It's necessary to see several velocity peaks so we don't accidentally trigger on noise right when the motor starts or when it is almost, but not quite, at equilibrium.  To do this, we'll need variables for holding the last cycle's measured RPM, a peak counter, and a constant to compare it to.

* Add these variables to top of the anonymous class

```
            private double lastRPM;
            private int peakCount;
            private final int TUNING_STABILITY_REQUIREMENT = 10;
```

Once we believe we the flywheel is stable, we need to take several hundred velocity reading and average them all together.  Add:

```
            private int measurementCount;
            private double totalRPM;
            private final int SAMPLES_TO_AVERAGE = 200;
```

As we take measurements, we'll need to put them into an instance of the linear regression class.  The Apache Commons Math library class that does linear regression is called `SimpleRegression`.  Add:
```
            private final SimpleRegression regression = new SimpleRegression();
```

Return to initialize(), and continue by resetting the variables `totalRPM`, `lastRPM`, `peakCount`, and `measurementCount` to `0`.

* Set them all at the same time with:

```
                totalRPM = lastRPM = peakCount = measurementCount = 0;
```

Assignment is **right associative**, which means that it works right-to-left.  First Java assigns 0 to `measurementCount`.  It then assigns `measurementCount` (which is 0) to `peakCount`, etc.  Notice that if you put the `integers` on the right and the `doubles` on the left, java won't complain, but if you put the `doubles` on the right and the `integers` on the left, Java will complain because they can't be auto cast.
```
                peakCount = measurementCount = totalRPM = lastRPM = 0; // You'll get an error
```
That's because lastRPM and totalRPM are `double` and `measurementCount` is an `int`.  Java wants to see the `double` cast to an `int`, and you might try
```
                peakCount = measurementCount = (int) totalRPM = lastRPM = 0;
```
but that won't work because `(int) lastRPM = lastRPM` doesn't make any sense.  You can always split up the assignment into multiple lines if you can't figure out what order things should be in... single line assignment is just to save a little space on the screen.

We also need to `clear()` the regression object to remove any data it had from a prior run:
```
                regression.clear();
```

Now we can return to the execute() override and

* Add a new local `double measuredRPM` as set it equal to `getMeasuredRPM()`.
Note that the `private` is missing.  This is a local variable: it doesn't belong to an instance of anything.  It will only stick around until the enclosing block is done executing, and then it will vanish.  Remember, if you make a local _class_ variable, that the class variable itself will vanish along with the reference it contains, but any object you created and assigned to that variable will only vanish if you didn't pass it out to another function that kept a copy of the reference for itself.
* Increment `peakCount` if `measuredRPM` is less `lastRPM`.
* set `lastRPM` to `measuredRPM` for the next time through the loop

`peakCount` will now keep rising every time we see a higher velocity reading followed by a lower velocity reading.  We won't be stable until we've reached our counting threshold, so...

* Add a check that returns from the method if `peakCount` is less than the `TUNING_STABILITY_REQUIREMENT`

Returning here helps keep out code less complicated.  If we don't have anything else to do, we might as well leave now.  We could have turned the logic around and put everything else inside an if{} block by writing...

```
                if (measurementCount >= SAMPLES_TO_AVERAGE) {
                   // do stuff here;
                }
   
```

but then we would just have one more level of indentation to deal with.

Next, we need to start collecting and counting data points.

* increase `totalRPM` by `measuredRPM`
* Increment `measurementCount`
* Add an `if` statement that returns from the method if `measurementCount` is less than `SAMPLES_TO_AVERAGE`

Again, if we didn't return here, we'd be adding yet another level of indentation, making our code ever harder to read, even if it was correct.

At this point in the code, we have stabilized and collected `SAMPLES_TO_AVERAGE` samples in `totalRPM`.  Now we can average the data and add it to `regression`.

```
                regression.addData(totalRPM / measurementCount, requestedVoltage);
```

This adds the average RPM to the x-axis, and the voltage used to get it on the y-axis.  Because this data collection process takes a while and we want to see what's going on, let's send some text to the log so we can watch the data being collected.  In Linux based operating systems, which Android is, there is a system-wide log that you can write to and read.  One of the programs used to read this log is called "logcat", and a copy of it runs inside of Android Studio.  You can see the log by clicking on the "cat" icon at the bottom-left of the screen, blue in the below photo because it is already selected:

<img width="241" height="322" alt="image" src="https://github.com/user-attachments/assets/1d03ae21-6b6a-4da8-8c0b-b6032bc8ca51" />

In the next column over there are several helpful buttons.  There's trashcan, pause, restart (when disconnected and you aren't getting any data), and a really useful one, "scroll to the end".  When you click this button, the log will scroll down as new data comes in automatically.  It's really useful for seeing what's happening as it happens.

<img width="518" height="110" alt="image" src="https://github.com/user-attachments/assets/3c94fd29-a67a-43ca-8046-e4d76f43e464" />

At the top of the logcat window there is a drop-down box to choose what device to monitor (`REV Robotics Control Hub v1.0` is what you want) and a filter textbox.  Only log entries that contain the text in this box will be shown.  We'll prefix all our log messages with `FTC20311` --- so if you type that into the filter box, you'll only see log messages from our code.  If you put extra unique tags in your log messages, you can filter to see just those tags.

* Add the log line:
```
                Log.i("FTC20311", "recorded (RPM <tab> volts) = " +
                        totalRPM / measurementCount + "\t" + requestedVoltage);
```
The first paramter, `"FTC20311"`, is the **topic** of the log entry.  The Andriod Studio version of logcat can't filter by just the topic, but other log readers can.  `Log` is the Java class that sends text to the Android log.  The letter that comes after tells you what kind of message it is.
* `.i` means **info**
* `.w` means **warning**
* `.e` means **error**
* `.d` means **debug**
* `.v` means **verbose**
* `.wtf` is only use for errors that are really bad and should never, ever, happen.

Back to programming...

* Reset `totalRPM`, `peakCount` and `measurementCount` back to `0` so we recheck stability and collect new datapoints.  
* Increase `requestedVoltage` by 1d.

That's the end of `execute()`.  We have everything we need to repeatedly increase the voltage and collect data points as we go.

Can you predict how we'll stop this process and get a final result?

# Override isFinished()

* Add an `@Override` for `public boolean isFinished()`

We can end the data collection process when the voltage has risen high enough.  Once the voltage is over 10, we should stop.

* Add a return that is true if requestedVoltage is over 10.

We are ready to print our results.

# Override end(interrupted)

* Add an `@Override` for `public void end (boolean interrupted)`
There's a chance that our command will be interrupted before it's finished.  If that happens, we don't want to print out garbage data, so we need to return if we know the process didn't run to completion.
* Add an `if` statement that returns if interrupted is true
* Print the results to logcat.  Write:
```
                Log.i("FTC20311", "detected kS = " + regression.getIntercept());
                Log.i("FTC20311", "detected kV = " + regression.getSlope());
```

As a convenience while tuning, we can set `kS` and `kV` right here with our results.  That way we can move straight to tuning our PIDs, or testing the motor `kS` and `kV` results if we wish.  Write:
```
                if (kS == 0) kS = regression.getIntercept();
                if (kV == 0) kV = regression.getSlope();
```

We'll also want to write out a sane guess for the PID's `P` term from this data.  Since we're going to need the PID very soon anyway, let's add it now so we can set the `P` term while we're here.  At the top of the subsystem class, under `// motor control`, add:
```
    private double pidP = 0;
    private PIDController basicPID = new PIDController(pidP, 0, 0);
```
Not we have to put the `pidP` assignment before the PIDController use of `pidP`, since field initializers run top-to-bottom.  Back at the bottom of the `end()` override, add 
```
                if (pidP==0) basicPID.setP(pidP = kV*8);
```
Notice we're using right-associative assignment again.  First we set `pidP` to `kV*8`, and then we pass `pidP` into `basicPID.setP`.

Whew!  That was a lot of work.  Subsystems are a lot to write.  Soon, we're going to test out some of these new commands, but, for now, [compare your code to mine.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/22-Create-cmdFindMotorConstants/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java)