FlywheelSubsystem's `periodic()` will be responsible for:

1. Keep a running list of recent battery voltages and average them
1. Sending exact voltages to the motor
1. Monitor the velocity to see if the flywheel has jammed

* Add a new private member variable under a new category comment `// motor control` that is an array of doubles called `voltageHistory` and initialize it with 8 copies of 12d
```
    private double[] voltageHistory = {12d, 12d, 12d, 12d, 12d, 12d, 12d, 12d};
```
The `d` means `double`.  You could also write 12.0.  The `[]` means that voltageHistory isn't just one double, it's a severa (and **array**) of them.  Arrays are similar to Lists, just a little more primitive: you can't make them longer without creating a new array.  But that's ok, we don't need our list to grow.  We're initializing it with 12d, because that's how many volts our battery will typically be.  Our goal is to shift all the values over by one slot, write in a new value that we measure in the first slot, then average the values.  That way the battery voltage we use in our calculations will be a short running average of measured values to reduce any measurement noise.
* Add another private member variable `double batteryVoltage`.

Start by shifting all the values one spot:
```
        System.arraycopy(voltageHistory, 0, voltageHistory, 1, voltageHistory.length - 1);
```
System.arraycopy does the work for us.  It take in a source array and index, a destination array and index, and the number of elements to copy.  Arrays are 0-indexed, which means that if there is only one element in the array it's at location 0.  Arrays are indexed this way, because the computer thinks of it as, "look for that element at the start of the array + 0 slots over".  We're copying from index 0 to index 1, and we're copying 1 fewer slots than the length of the array so we don't try to copy off the end of the array.

Next, fill the first slot, `voltageHistory[0]`, with the voltage from `controlHubVSensor`.
```
   voltageHistory[0] = controlHubVSensor.get<search for what you think is right!>
```

Now we need to get the average.  Of this array.  We _could_ write a loop and add up all the values and divide by the length... but there's a better way.  Averaging a list of number is _so common_.... I 'm sure you can see where this is going.

Let's install another library.  We'll need it later, anyway, so we might as well take advantage of **Apache Commons Math**, a very well-known and widely used Java library that supports math.  You'll need to add a dependency to your TeamCode `build.gradle` file.  Remember doing that for SolversLib earlier?  Add the line
```
    implementation "org.apache.commons:commons-math3:3.6.1"
```
to the dependencies block of that file, then do a `Sync Project with Gradle Files`.  (That's the elephant-with-arrow).

* Use the function `StatUtils.mean(...)` to get the average value of the numbers is `voltageHistory` and assign it to batteryVoltage
```
        batteryVoltage = StatUtils.mean(voltageHistory);
```

Now we need to get the voltage that we're going to apply to the motor.  But... from where?  Remember that this is a command=based library.  We don't actually know what command will be _supplying_ us with voltages.  Hmm...  _supply_...  When someone is going to be giving you values, you should let them do it through a supplier!  So let's 
* Add a private member variable `DoubleSupplier motorVoltageSupplier`, along with a `double motorVoltage`.
Then, get a value using `motorVoltageSupplier` and write it to `motorVoltage`.
```
        motorVoltage = motorVoltageSupplier._you figure out what to put here_
```

Next we want to loop through all of the flywheel motors that have been added and apply the appropriate voltage to the motor.  To do that, Java has a cool kind of for loop that can automatically loop through all the elements of a list.  It looks like this:
```
for (_ElementType_ instanceName : listName) {...}
```
So, for instance, if we had a list of Doubles, we might write:
for (Double thisDouble : listOfDoubles) {...}
```
* Loop through the list of `DcMotorEx` inside `flywheelMotors`.  Write:
```
        for (DcMotorEx flywheelMotor : flywheelMotors) {
```
Now we need to send voltages to each `flywheelMotor`.  But there's a little trick we need to observe: the power we set on a motor isn't a voltage.  Is a fraction of the _current battery voltage_.  The problem is that the battery voltage changes over time, and what we need to do is send an exact number of volts out.  Of course, we already calculated the `batteryVoltage`, so how do we use it to find the fraction we need to send to each motor?  That's just the fraction of the _batteryVoltage_ that is _motorVoltage_, which is just...
```
            flywheelMotor._you figure out what to put here_(motorVoltage / batteryVoltage);
```

Last, we need to monitor to see if the motor has jammed.  We'll count how many times we see the motor not spin when we expect it to be spinning, and if it exceeds some number, we'll consider the flywheel jammed.  Under a new category `// Behavior Monitoring` add the new member variable `jamCounter` to keep track of how many cycles we think we've been jammed for.  Add a 'isJammed' to remember whether or not we are jammed.  Also add some constants: `JAMMED_WHEN_COUNT_IS` to tell us how large we should let jamCounter get before we consider ourselves jammed, and `JAMMED_WHEN_RPM_BELOW` which tells us how slow we need to be going to be before we count it as a jam event.  Write:
```
    // Behavior Monitoring
    private int jamCounter = 0;
    private boolean isJammed = false;
    private final int JAMMED_WHEN_COUNT_IS = 100;
    private final double JAMMED_WHEN_RPM_BELOW = 60;
```

`final` means that this variable cannot be reassigned after this initial assignment.  When we're talking about a native type, like `int`, that means the variable is constant.  Note that an object variable can also be made final, but that just means that the reference can't be changed, not that the object itself can't be manipulated.

Back in `periodic()`, we'll need to see if the current velocity of the motor is below JAMMED_WHEN_RPM_BELOW.  We'll need to exclude the case where the motor is simply turned off.  The motor constant `kS` tells us how many volts it takes to get the motor moving at all.  Let's only check for jamming if we're at least at 2x that value.  Go ahead and add
* Add a private member double for `kS` under `// motor control`

The library's `getVelocity()` function works on counts per second, not RPM, so we'll write a utility method later to convert it for us.  For now, let's just pretend we already wrote it, and write:
```
        boolean posibleJam = (motorVoltage > kS * 2d && getCurrentRPM() < JAMMED_WHEN_RPM_BELOW);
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

Here, we want the `jamCounter` to go up if `posibleJam` is true, otherwise we want to reset it to `0`.
* Write:
```
        jamCounter = posibleJam ? jamCounter+1 : 0;
        
```
* Record whether or not we are jammed in `isJammed`.  Write:
```
        isJammed = _figure out what to put here_
```
 
Finally, we need to write a quick function to return RPM:
```
    private double getCurrentRPM() {
        return encoderMotor.getVelocity() / countsPerFlywheelRotation * 60d;
    }
```

Compare what you've written against [my example]().
