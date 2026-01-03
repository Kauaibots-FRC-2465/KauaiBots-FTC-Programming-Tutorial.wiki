The next subsystem we are going to create will `GenericMotorSubsystem` which we will use for moving game elements around.  We simply want the ability to, with Commands:

1. Set a power
2. Set a velocity
3. Move forward or backward some number of rotations either from where we are right now or from the last setpoint (that we might not yet have arrived at)
4. Brake or coast when we want
5. Be able to tune.

Basically, all the functions of MotorEx (we care about for now), but wrapped up with Commands.  It doesn't sound like much... but recall the previous lesson: to do it right is actually somewhat complicated.  We don't want to have to deal with these nuances for every motor we use, so having a "generic motor" that deals with this difficulty is a pretty useful thing.  Later, you can always expand these subsystem's capabilities to include additional functionality, if you wish.

We're going start by dealing with **I2C spamming**.  Sending the same value to a motor repeated is a quick way to slow your robot down.  We'll deal with it by writing a small utility class inside our `GenericMotorSubsystem` called `DcMotorExCache`.  Its purpose is **cache**, or remember, previously sent motor commands, so we can avoid sending the same value multiple times.

# Create `DcMotorExCache`
* Create a new `GenericMotorSubsystem` that extends the correct class and is in the correct package.
* Create the nested private class named `DcMotorExCache`.
Nested means you just put the class directly inside the parent class.  A nested (non-static) class instances will have access to their parent's member variables and vice versa.

Example':
```
public class a extends b {
    private class c {
```

## Add fields
* Define the fields
- `lastValue` (double): stores the last commanded motor value.
- `lastValueInSteps` (int): stores the last value after it has been quantized into discrete steps.
- `quantization` (double, final): the step size for rounding values.
- `isValid` (boolean): indicates if the cache currently holds a valid value, set to false.

## Add a constructor
* Write a private constructor that accepts a `double quantization` value and stores it internally.
The **quantized step size** is the smallest change the hardware sees between two distinct values.  For instance, the velocity controller can't tell the difference between `.setVelocity(12)` and `.setVelocity(14)`.  They both look like `.setVelocity(20)`, because the quantization step size is 20.  The next lowest value it sees as being different is `.setVelocity(0)` and the next highest is `.setVelocity(40)`.

## Add isValid()
* Write an `invalidate` method that sets `isValid` to false.
Some actions we take, such as switching modes, might make the controller forget what the previous value was for the mode that was left.  For instance, if we are in velocity(5), and switch to power(0), then back to velocity(5), we can't promise the controller will remember it was previously set to 5.  We need to send the 5 again, even though we previously sent 5.  Invalidating the cache means, "no matter what, send the next value."
## Add cacheAndGate()
* Write a `cacheAndGate` method that takes a `double newValue`.
To gate an action means to decide whether or not to do the action.  We're going to cache the given value and `return `true` if the caller should a command to the motor, and `false` if it shouldn't bother.  Inside the function:
* Quantizes newValue into integer steps:
```
            int valueInSteps = (int) Math.round(newValue/quantization);
```
So, for example, `.setVelocity(14)` would be quantized to (int) round(14/20) -> (int) round(0.7) -> (int) 1.0 -> 1 -> `.setVelocity(1*quantization)` which is `.setVelocity(20)`.
* Copy value into lastValue.  Because value is a double and represents what the user thinks of as the setpoint, we need to remember it even if we decide the change is not meaningful.
* if lastValueInSteps is the same as valueInSteps and isValid is true then `return false` because there was no meaningful change made
* Set isValid to true and copy valueInSteps into lastValueInSteps
* `return true` because the change was meaningful and we stored it
## Add some getters
* Write `getAsInt` to return lastValueInSteps
* Write `getRotations` to return lastValue/countsPerRotation (countsPerRotation will be define in the parent class presently.  This method will be a convenience to us later because we will store ticks but want to see it in rotations)
* Write `get` to return lastValue
 returns the cached value in steps.
- `getRotations()`: returns the last value divided by `countsPerRotation` (assume `countsPerRotation` is defined in the parent class). This is useful when you want to know how many motor rotations the value represents.
- `get()`: returns the raw last value.
## Close the class
Don't forget the closing brace for the nested class.  This nested class is now ready to be used by `GenericMotorSubsystem` for more efficient motor control loops.

[Compare this code to mine](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/32-Create-DcMotorExCache-inside-GenericMotorSubsystem/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java).
