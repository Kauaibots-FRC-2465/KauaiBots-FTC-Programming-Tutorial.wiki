In the last few lessons we built the tools we need to *measure* kS and kV and even set a rough PID P value.  Now we're going to use those values to command the flywheel to spin at a target speed.

We're going to add two new commands:

1. `cmdSetRPM(...)` - spin the flywheel to a target **RPM**
2. `cmdSetIPS(...)` - spin the flywheel to a target **surface speed** in **inches per second** (IPS)

We won't need to write the same thing twice: `cmdSetIPS(...)` will just call `cmdSetRPM(...)` after converting units.

# Add cmdSetRPM

We want a command that:
* lets the caller provide a target RPM over time (a `DoubleSupplier`)
* lets the caller decide when the command ends (a `BooleanSupplier`)
* continuously computes the voltage we should apply to the motor (PID + feedforward)

## Create the method
Add this new public method to `FlywheelSubsystem` below the `cmdFindMotorConstants` factory method:

```
public Command cmdSetRPM(DoubleSupplier rpm, BooleanSupplier isFinished) {
    return new OverrideCommand (this) {
        
    };
}
```

This is the same pattern we've been using:
* We return a `Command`
* We create an anonymous class that extends `OverrideCommand`
* We require `this` subsystem so no other flywheel command that alters the speed of the flywheel can run at the same time

## Override initialize()
* Inside the anonymous class, add:

```
    @Override public void initialize()
```

In `initialize()`, we need to set the two suppliers that `periodic()` already uses:
* `stableRPMSupplier` — what RPM we'll consider “stable”
* `motorVoltageSupplier` — the voltage we want to apply each loop

Inside initialize, write:

```
                stableRPMSupplier = rpm;
                motorVoltageSupplier = () -> {
                    double requestedRpm = rpm.getAsDouble();
                    basicPID.setSetPoint(requestedRpm);
                    double correction = basicPID.calculate(getMeasuredRPM());
                    return correction + kS * Math.signum(requestedRpm) + kV * requestedRpm;
                };
```
We are not directly spinning the motor in this command.  The command only supplies the desired voltage through `motorVoltageSupplier` which is picked up by the `periodic()` we wrote earlier.

* The voltage expression has three parts:
  1. `correction` from the PID (to fix error)
  2. `kS` (to overcome friction / constant torque)
  3. `kV * rpm` (the main speed-vs-voltage relationship)

## Override isFinished()
The caller decides when to stop by providing a `BooleanSupplier`, which we will just pass on.  The command can be ended in three ways: interrupting it (another Command that uses the same subsystem runs), canceling it (you can cancel any command if you have a reference to it or cancel whatever the current command is using in the subsystem), or by returning `true` from this `BooleanSupplier`. 

Add:

```
        @Override
        public boolean isFinished() {
            return isFinished.getAsBoolean();
        }
```

That's it.  When this command ends (or is interrupted), either the next command will take over speed control, or the default command (`cmdStop()`) will take over and stop the flywheel.

# Add cmdSetIPS

Sometimes it's more convenient to give the flywheel speed as a **surface velocity**.  So we'll write another command that accepts inches/second (IPS) and converts to RPM.

## Create the method
Add:

```
public Command cmdSetIPS(DoubleSupplier ips, BooleanSupplier isFinished) {
    return cmdSetRPM(() -> ips.getAsDouble() / Math.PI / flywheelDiameterInches * 60d, isFinished);
}
```

### Why that conversion works
* Flywheel circumference = `π * diameter` (inches per rotation)
* rotations per second = `IPS / (π * diameter)`
* RPM = rotations per second * 60

So:

`RPM = IPS / (π * diameter) * 60`

# Compare your code

Compare what you wrote against [my example.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/25-Create-cmdSetRPM-and-cmdSetIPS/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java)
