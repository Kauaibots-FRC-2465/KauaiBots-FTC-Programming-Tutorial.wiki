We've finished the internal plumbing of our subsystem, now it's time to write the public-facing commands used to run it.  We'll use our `OverrideCommand(this)` pattern again to ensure that if we tell the motor to, say, spin at 500 RPM, it stops any previous command trying to move it to a specific position. 

# Create cmdSetPower
Let's start with the simplest way to move: raw power. 

* Add a new public method `cmdSetPower(DoubleSupplier power)`.
* Return a `new OverrideCommand(this)`.
* In `initialize()`, call `switchModes(RUN_WITHOUT_ENCODER)`.
* In `execute()`, call our private `setPower()` method, passing in the value from the supplier.

```
    public Command cmdSetPower(DoubleSupplier power) {
        return new OverrideCommand(this) {
            @Override
            public void initialize() {
                switchModes(RUN_WITHOUT_ENCODER);
            }

            @Override
            public void execute() {
                setPower(power.getAsDouble());
            }
        };
    }
```

Because we called `switchModes` in `initialize`, we know the motor is in the right state before `execute` ever runs. And because `setPower` uses our cache, we won't spam the I2C bus if the request hasn't changed.

# Create cmdSetRPM and cmdMoveTo

Now it's your turn. Use the same pattern to create the next two commands.

* Create `public Command cmdSetRPM(DoubleSupplier rpm)`. 
  * It should switch the mode to `RUN_USING_ENCODER` in `initialize()` and call `setRPM()` in execute.

* Create `public Command cmdMoveTo(DoubleSupplier rotations)`.
  * It should call `moveTo()` _and_ switch the mode to `RUN_TO_POSITION` in `initialize()` and call `moveTo()` in execute.
  * Don't forget the "nasty requirement" of this mode.  To prevent the motor from jerking, you must also call `moveTo()` immediately before you call `switchModes()` inside your `initialize()` method.

[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/38-Create-cmdSetPower%2C-cmdSetRPM%2C-and-cmdMoveTo/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/GenericMotorSubsystem.java)