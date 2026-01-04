# cmdBrakeOrFloat

We're going to offer commands that allow us to immediately brake or coast (0-power free spin) the motor.  We'll have a private version that takes a parameter and later add two public versions with no parameters.

* Create `private Command cmdBrakeOrFloat(DcMotor.ZeroPowerBehavior zeroPowerBehavior)` method that returns a `new OverrideCommand(this)`.
* Override `initialize()`, and in it call `setZeroPowerBehavior(zeroPowerBehavior)` to set the requested stopping style, the `switchModes` to `RUN_WITHOUT_ENCODER` and `setPower` to zero.
* Note our `OverrideCommand` will run until interrupted by default, calling an empty `execute()` each loop.

# Create cmdWaitUntilInPosition

When we use `cmdMoveTo`, the command starts the motor moving, but it doesn't stop when the motor arrives.  If the command did exit and user sets a default command for the subsystem, it would no longer be possible to hold the destination position on arrival.  In order to make it possible to get both behaviors (end on arrival, don't end on arrival), we need a command to wait until we are within some chosen tolerance from the setpoint.

* Add a `public Command cmdWaitUntilInPosition(double rotationsTolerance)` that returns a new WaitUntilCommand(...)`.
* Inside the lambda, check if the absolute difference between `getMeasuredRotations()` and our last requested position (`lastRTPcounts.getRotations()`) is less than the `rotationsTolerance`.

# Create Tuning Commands

Just like we did for the flywheel, we want to be able to "nudge" our PID values while the robot is running to find the sweet spot. We'll add three helper commands that adjust our coefficients and print the new values to Logcat.

* Add `private Command cmdChangePositionP(double scale)` that returns an `InstantCommand`
* Have the `InstantCommand` multiplies `positionP` by `scale`, call `setMotorCoefficients` to update the hardware (pass the new position P along with the other current values), and log the new `positionP`.

* Add `private Command cmdChangePositionPower(double amount)` that returns an `InstantCommand`
* Have the `InstantCommand` increase `positionPower` by `amount`, clamped between 0 and 1 using `MathUtils.clamp` which you can import from SovlersLib.
* Then call `setMotorCoefficients` to update the hardware (pass the new `positionPower` along with the other current values), and log the new `Position power`.

* Add `private Command cmdChangeVelocityP(double scale)` that returns an `InstantCommand`
* Have the `InstantCommand` multiplies `velocityP` by `scale` and call `setMotorCoefficients` to update the hardware (pass the new velocity P along with the other current values)`.  You don't need to log this value here.  We'll need to log it continuously during tuning.

Readability is very important when writing code.  When we write our BallhandlerSubsystem, we want our instructions to be as clear as possible.  That's why we're now going to write multiple "helper" Commands to make use of our "Don't Repeat Yourself" commands that we wrote above, even though they are so closely related.
 
* Add this slew of helper Commands:
```
    public Command cmdStop() { return cmdSetPower(()->0); }
    public Command cmdBrake() { return cmdBrakeOrFloat(BRAKE); }
    public Command cmdFloat() { return cmdBrakeOrFloat(FLOAT); }
    public Command cmdAdvanceFromHere(DoubleSupplier rotations) { return cmdMoveTo (() -> getMeasuredRotations() + rotations.getAsDouble()); }
    public Command cmdAdvanceFromSetpoint(DoubleSupplier rotations) { return cmdMoveTo (() -> getMeasuredRotations() + rotations.getAsDouble()); }
    public Command cmdRegressFromHere(DoubleSupplier rotations) { return cmdMoveTo (() -> getMeasuredRotations() - rotations.getAsDouble()); }
    public Command cmdRegressFromSetpoint(DoubleSupplier rotations) { return cmdMoveTo (() -> lastRTPcounts.getRotations() - rotations.getAsDouble()); }
    public Command cmdMoveToAndWait(double rotations) { return cmdMoveTo(()->rotations).raceWith(cmdWaitUntilInPosition(rotations)); }
    public Command cmdAdvanceFromHereAndWait(double rotations) { return cmdMoveToAndWait (getMeasuredRotations() + rotations); }
    public Command cmdAdvanceFromSetpointAndWait(double rotations) { return cmdMoveToAndWait (getMeasuredRotations() + rotations); }
    public Command cmdRegressFromHereAndWait(double rotations) { return cmdMoveToAndWait (getMeasuredRotations() - rotations); }
    public Command cmdRegressFromSetpointAndWait(double rotations) { return cmdMoveToAndWait (lastRTPcounts.getRotations() - rotations); }
    public Command cmdIncreasePositionP() { return cmdChangePositionP(1.02); }
    public Command cmdDecreasePositionP() { return cmdChangePositionP(1.0/1.02); }
    public Command cmdIncreasePositionPower() { return cmdChangePositionPower(.05); }
    public Command cmdDecreasePositionPower() { return cmdChangePositionPower(-.05); }
    public Command cmdIncreaseVelocityP() { return cmdChangeVelocityP(1.02); }
    public Command cmdDecreaseVelocityP() { return cmdChangeVelocityP(1.0/1.02); }

```

[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/38-Create-cmdSetPower%2C-cmdSetRPM%2C-and-cmdMoveTo/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)