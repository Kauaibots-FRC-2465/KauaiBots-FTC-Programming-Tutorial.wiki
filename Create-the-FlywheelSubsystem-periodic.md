FlywheelSubsystem's `periodic()` will be responsible for:

1. Keep a running list of recent battery voltages and average them
1. Sending battery voltage corrected powers to the motor
1. Monitor the velocity to see if the flywheel has jammed

* Add a new private member variable under a new category comment `// motor control` that is an array of doubles called `voltageHistory` and initialize it with 8 copies of 12d
```
    private double[] voltageHistory = {12d, 12d, 12d, 12d, 12d, 12d, 12d, 12d};
```
The `d` means `double`.  You could also write 12.0.  The `[]` means that voltageHistory isn't just one double, it's several (an **array**) of them.  Arrays are similar to Lists, just a little more primitive: you can't make them longer without creating a new array.  But that's ok, we don't need our list to grow.  We're initializing it with 12d, because that's how many volts our battery will typically be.  Our goal is to shift all the values over by one slot, write in a new value that we measure in the first slot, then average the values.  That way the battery voltage we use in our calculations will be a short running average of measured values to reduce any measurement noise.
* Add another private member variable `double batteryVoltage = 12d`.

* Copying all but the last values in the array up by one index
```
        System.arraycopy(voltageHistory, 0, voltageHistory, 1, voltageHistory.length - 1);
```
System.arraycopy does the work for us.  It takes a source array and index, a destination array and index, and the number of elements to copy.  Arrays are 0-indexed, which means that if there is only one element in the array it's at location 0.  Arrays are indexed this way, because the computer thinks of it as, "look for that element at the start of the array + 0 slots over".  We're copying from index 0 to index 1, and we're copying 1 fewer indices than the length of the array so we don't try to copy the last index past the end of the array.

Next, fill the first slot, `voltageHistory[0]`, with the voltage from `controlHubVSensor`.
```
   voltageHistory[0] = controlHubVSensor.get<search for what you think is right!>
```

Now we need to get the average of this array.  We _could_ write a loop and add up all the values and divide by the length, but there's a better way.  Averaging a list of numbers is _so common_... well, I hope you can see where this is going!

Let's install another library.  We'll need it later, anyway, so we might as well take advantage of **Apache Commons Math**, a very well-known and widely used Java library that adds many common math functions.  You'll need to add a dependency to your TeamCode `build.gradle` file.  Remember doing that for SolversLib earlier?  Add the line
```
    implementation "org.apache.commons:commons-math3:3.6.1"
```
to the dependencies block of that file, then do a `Sync Project with Gradle Files`.  (That's the elephant-with-arrow).

* Use the function `StatUtils.mean(...)` to get the average value of the numbers in `voltageHistory` and assign it to batteryVoltage
```
        batteryVoltage = StatUtils.mean(voltageHistory);
```

We need to get the voltage that we want to apply to the motor.  But... from where?  Remember that this is a command-based library.  We don't actually know what command will be _supplying_ us with voltages.  Hmm...  _supply_...  When someone is going to be giving you values, you should let them do it through a supplier!  So let's...
* Create a default `private final DoubleSupplier idle` that just returns 0 and put a reference to it into a `private DoubleSupplier motorVoltageSupplier`.  We want `idle` to be `final` so nobody changes idle to do something different.  Then create a `double motorVoltage` to hold a copy of whatever is currently being applied to the motor.  Write:
```
    private final DoubleSupplier idle = () -> 0;
    private DoubleSupplier motorVoltageSupplier = idle; // Commands must provide their own supplier
    private double motorVoltage;
```
We will require that commands set motorVoltageSupplier in their initialize().  Back in `periodic()`, get a value using `motorVoltageSupplier` and write it to `motorVoltage`.
```
        motorVoltage = motorVoltageSupplier._you figure out what to put here_
```

Next we want to loop through all of the flywheel motors that have been added and apply the appropriate voltage to the motor.  To do that, Java has a cool kind of for loop that can automatically loop through all the elements of a list.  It looks like this:
```
for (_ElementType_ instanceName : listName) {...}
```
So, for instance, if we had a list of Doubles, we might write:
```
for (Double thisDouble : listOfDoubles) {...}
```
* Loop through the list of `DcMotorEx` inside `flywheelMotors`.  Write:
```
        for (DcMotorEx flywheelMotor : flywheelMotors) {
```
Now we need to send voltages to each `flywheelMotor`.  But there's a little trick we need to observe: the "power" we set on a motor isn't a voltage or a power, it is equivalent to a fraction of the _current battery voltage_.  The problem is that the battery voltage changes over time, and what we need to do is send an exact number of volts out.  We already calculated the `batteryVoltage`: how do we use it to find the fraction we need to send to each motor?  That's just the fraction of the _batteryVoltage_ that is _motorVoltage_, which is just...
```
            flywheelMotor._you figure out what to put here_(motorVoltage / batteryVoltage);
```

Last, we need to monitor to see if the motor has jammed.  We'll count how many times we see a driven motor not spin at some minimum rate, and when the count is at least equal to some threshold, we'll consider the flywheel jammed.  The loop runs about 50-100 times every second, so a count of 50 would mean we have been jammed for at least a half-second.  When we first apply power, it may take a moment for the flywheel to start spinning, and we don't want to consider that a jam.  Under a new category `// Behavior Monitoring` add the new member variable `jamCount` to keep track of how many cycles we think we've been jammed for.  Add a 'isJammed' to remember whether or not we are jammed.  Also add some constants: `JAMMED_WHEN_COUNT_IS` to tell us how large we should let jamCount get before we consider ourselves jammed, and `JAMMED_WHEN_RPM_BELOW` which tells us how slow we need to be going to be before we count it as a jam event.  Write:
```
    // Behavior Monitoring
    private int jamCount = 0;
    private boolean isJammed = false;
    private final int JAMMED_WHEN_COUNT_IS = 50;
    private final double JAMMED_WHEN_RPM_BELOW = 60;
```

`final` means that this variable cannot be reassigned after this initial assignment.  When we're talking about a native type, like `int`, that means the variable is constant.  Note that an object variable can also be made final, but that just means that the reference can't be changed, not that the object itself can't be manipulated.

Back in `periodic()`, we'll need to see if the current velocity of the motor is below JAMMED_WHEN_RPM_BELOW.  We'll need to exclude the case where the motor is simply turned off.  The motor constant `kS` tells us how many volts it takes to get the motor moving at all.  Let's only check for jamming if we're at least at 2x that value.  We don't know what kS is right now, so for now, set it to 0 and we'll measure it later.  Go ahead and...
* Add a private member double for `kS = 0.` under `// motor control`.

The library's `getVelocity()` function works on counts per second, not RPM, so we'll write a utility method in a moment to convert it for us.  For now, let's just pretend we already wrote it, and write:
```
        boolean possibleJam = (motorVoltage > kS * 2d && getCurrentRPM() < JAMMED_WHEN_RPM_BELOW);
```

A common pattern in programming is "if something is true, use this value.  If it's false, use this other value."  For instance:

```
if (something is true) a = 5; else a = 4;
```

The **ternary conditional operator** helps us write this in a shorter way.  It looks like:
```
  _something true or false_ ? _if true use this value_ : _if false use this value_
```

And it's used like this:
```
   numberBurgers = reallyHungry ? 2 : 1;
```

If `reallyHungry` is `true`, `numberBurgers` is assigned `2`.  If `reallyHungry` is `false`, it is assigned `1`.

Here, we want the `jamCount` to go up if `possibleJam` is true, otherwise we want to reset it to `0`.
* Write:
```
        jamCount = possibleJam ? jamCount+1 : 0;
        
```
* Record whether or not we are jammed in `isJammed`.  Write:
```
        isJammed = _figure out what to put here_
```
 
Finally, we need to write a quick function to return RPM.  There's a possibility this could be called before the user ever adds a motor.  If that happens, we'd crash if we don't catch it.  If there's no encoder motor, just return 0.  Write: 
```
    private double getCurrentRPM() {
        if (encoderMotor == null) return 0;
        return encoderMotor.getVelocity() / countsPerFlywheelRotation * 60d;
    }
```

Compare what you've written against [my example](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/19-Create-the-FlywheelSubsystem-periodic/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java).
