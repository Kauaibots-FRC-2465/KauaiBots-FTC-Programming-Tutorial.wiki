FlywheelSubsystem's `periodic()` will be responsible for:

1. Keep a running list of recent battery voltages and average them
1. Sending battery voltage corrected powers to the motor
1. Monitor the velocity to see if the flywheel has jammed
1. Monitor the velocity to see if the flywheel is stable

* Add a new private member variable under a new category comment `// motor control` that is an array of doubles called `voltageHistory` and initialize it with 8 copies of 12d

```
    private double[] voltageHistory = {12d, 12d, 12d, 12d, 12d, 12d, 12d, 12d};
```

The `d` means `double`.  You could also write 12.0.  The `[]` means that voltageHistory isn't just one double, it's several (an **array**) of them.  Arrays are similar to Lists, just a little more primitive: you can't make them longer without creating a new array.  But that's ok, we don't need our list to grow.  We're initializing it with 12d, because that's how many volts our battery will typically be.  Our goal is to shift all the values one index toward the end, write in a new value that we measure in the first (0) index, then average the values.  That way the battery voltage we use in our calculations will be a short running average of measured values to reduce any measurement noise.

* Add another private member variable `double batteryVoltage = 12d`.

* @Override periodic() by writing:
```
    @Override
    public void periodic() {
```

* Use a library call to copy all but the last values in the array up by one index

```
        System.arraycopy(voltageHistory, 0, voltageHistory, 1, voltageHistory.length - 1);
```
System.arraycopy does the work for us.  It takes a source array and index, a destination array and index, and the number of elements to copy.  You could find this library function yourself by Googling _copy array java_.  Arrays are 0-indexed, which means that if there is only one element in the array it's at location 0.  Arrays are indexed this way, because the computer thinks of it as, "look for that element at the start of the array + 0 slots over".  We're copying from index 0 to index 1, and we're copying 1 fewer indices than the length of the array so we don't try to copy the last index past the end of the array.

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

The motor is controlled by voltage, but we'll still need to get the RPM the flywheel is supposed to going so we know when it's stable.  We'll need to get the voltage that we want to apply to the motor.  But... from where?  Remember that this is a command-based library.  We don't actually know what command will be _supplying_ us with voltages yet.  Hmm... "_supply_"...  When someone is going to be giving you values, you should let them do it through a supplier!  So let's...

* Create a new variable category comment at the top of the class called `// command inputs`
* Create a default `private final DoubleSupplier stop` that just returns 0 and add it to the category, and two `private DoubleSupplier` variables `stableRPMSupplier` and `motorVoltageSupplier` that are initialized to hold a reference to `stop`.  Write:

```
    // command inputs
    private final DoubleSupplier stop = () -> 0;
    private DoubleSupplier stableRPMSupplier = stop; // Commands change this to their own supplier
    private DoubleSupplier motorVoltageSupplier = stop; // Commands change this to their own supplier
```

We want `stop` to be `final` so nobody changes `stop` to do something different.  We'll require our commands to update the other two variables with their own suppliers in their initialize(), so we made a comment about it to reminder ourselves of that later.

* Create a `double motorVoltage` in `// motor control` to hold the voltage is currently being applied to the motor.

```
    private double motorVoltage;
```

* Create a `double stableRPM` in `// behavior monitoring` to hold the current target RPM used to determine stability.
```
    // behavior monitoring
    private double stableRPM;
```

Back in `periodic()`, get values from `stableRPMSupplier` and `motorVoltageSupplier` and write them to `stableRPM` and `motorVoltage`.
```
        stableRPM = stableRPMSupplier.getAsDouble();
        motorVoltage = motorVoltageSupplier.getAsDouble();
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
        }
```
Now we need to send voltages to each `flywheelMotor`.  But there's a little trick we need to observe: the "power" we set on a motor isn't a voltage or a power, it is equivalent to a fraction of the _current battery voltage_.  The problem is that the battery voltage changes over time, and what we need to do is send an exact number of volts out.  We already calculated the `batteryVoltage`: how do we use it to find the fraction we need to send to each motor?  That's just the fraction of the _batteryVoltage_ that is _motorVoltage.

* Inside the for loop write:
```
            flywheelMotor.setPower(motorVoltage / batteryVoltage);
```

We need to monitor to see if the motor has jammed.  We'll count how many times we see a driven motor not spin at some minimum rate, and when the count is at least equal to some threshold, we'll consider the flywheel jammed.  The loop runs about 50-100 times every second, so a count of 50 would mean we have been jammed for at least a half-second.  When we first apply power, it may take a moment for the flywheel to start spinning, and we don't want to consider that a jam.  Under the category `// behavior monitoring` add the new member variables `jamCount` to keep track of how many cycles we think we've been jammed for.  Add an 'isJammed' to remember whether or not we are jammed.  Also add some constants: `JAMMED_WHEN_COUNT_IS` to tell us how large we should let jamCount get before we consider ourselves jammed, and `JAMMED_WHEN_RPM_BELOW` which tells us how slow we need to be going to be before we count it as a jam event.  Add these to the top of the class in `// behavior monitoring`:
```
    private int jamCount = 0;
    private boolean isJammed = false;
    private final int JAMMED_WHEN_COUNT_IS = 50;
    private final double JAMMED_WHEN_RPM_BELOW = 60;
```

`final` means that a variable cannot be reassigned after this initial assignment.  When we're talking about a _native type_, like `int`, that means the variable is effectively a constant.  We use ALL_CAPS_WITH_UNDERSCORES for constants.  Note that an object variable can also be made final, but that just means that the reference can't be changed, not that the object itself can't be manipulated.  Even though a variable that is non-native might be final, it's not automatically a constant.

Back in `periodic()`, we'll need to see if the current velocity of the motor is below JAMMED_WHEN_RPM_BELOW.  We'll need to exclude the case where the motor is simply turned off.  The motor constant `kS` tells us how many volts it takes to get the motor moving at all.  Let's only check for jamming if we're at least at 2x that value.  We don't know what kS is right now, so for now, set it to 0 and we'll measure it later.  Add `kS`, and another variable we'll need later, `kV`...
* Add a private member doubles for `kS = 0` and `kV = 0` under `// motor control`.

The DcMotorEx `getVelocity()` method works on counts per second, not RPM, so we'll write a utility method in a moment to convert it for us.  For now, let's just pretend we already wrote it, and write:
```
        double measuredRPM = getMeasuredRPM();
        boolean possibleJam = (motorVoltage > kS * 2d && measuredRPM < JAMMED_WHEN_RPM_BELOW);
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
        isJammed = jamCount >= JAMMED_WHEN_COUNT_IS;
```

Now let's go back and add almost identical code for determining if the flywheel is stable.

* Add more member variables under `// behavior monitoring`:
```
    private int stableCount = 0;
    private boolean isStable = false;
    private final int STABLE_WHEN_AT_SETPOINT_COUNT = 6;
    private double stabilityTolerance = 60;
```
Being below 1 rotation per second to consider something jammed is probably not going to change from flywheel design to flywheel design, but we'll let the tolerance be a variable so the user can adjust it if they want.  

* Under the `boolean possibleJam = ` line, add a new line for `boolean rpmWithinTolerance =` that computes whether the measured RPM is within stabilityTolerance of the target stableRPM.

```
        boolean rpmWithinTolerance = Math.abs(_you decide what to put here_) < _and here_;
```

* Under `jamCount =` add a parallel `stableCount =` statement.
* Under `isJammed =` add a parallel `isStable =` statement.
 
We need to write a quick function to return RPM.  There's a possibility this could be called before the user ever adds a motor.  If that happens, we'd crash if we don't catch it.  If there's no encoder motor, just return 0.  Write: 
```
    private double getMeasuredRPM() {
        if (encoderMotor == null) return 0;
        return encoderMotor.getVelocity() / countsPerFlywheelRotation * 60d;
    }
```

The users of the library will want to be able to see the contents of isJammed and isStable, but we don't want them to have the ability to alter these variables from outside the subsystem.  Rather than make them public, we'll follow the standard Java practice of creating **getter** functions for them.

* Write:

```
    public boolean getIsJammed() {
        return isJammed;
    }
```

* And then write a parallel version for isStable.

Compare what you've written against [my example](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/19-Create-the-FlywheelSubsystem-periodic/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java).
