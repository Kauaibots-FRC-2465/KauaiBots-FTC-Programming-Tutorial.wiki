In the last few lessons we built the tools we need to *measure* kS and kV and even set a rough PID P value.  Now we're going to actually **use** those values to command the flywheel to spin at a target speed.

We're going to add two new commands:

1. `cmdSetRPM(...)` — spin the flywheel to a target **RPM**
2. `cmdSetIPS(...)` — spin the flywheel to a target **surface speed** in **inches per second** (IPS)

The cool part: `cmdSetIPS(...)` will just call `cmdSetRPM(...)` after converting units.

# Add cmdSetRPM

We want a command that:
* lets the caller provide a target RPM over time (a `DoubleSupplier`)
* lets the caller decide when the command ends (a `BooleanSupplier`)
* continuously computes the voltage we should apply to the motor (PID + feedforward)

## Create the method
Add this new public method to `FlywheelSubsystem` (near your other command factory methods like `cmdStop()` and `cmdFindMotorConstants()`):

```
public Command cmdSetRPM(DoubleSupplier rpm, BooleanSupplier isFinished) {
    return new OverrideCommand (this) {
        
    };
}
```


This is the same pattern we've been using:
* We return a `Command`
* We create an anonymous class that extends `OverrideCommand`
* We require `this` subsystem so no other flywheel command can run at the same time

## Override initialize()
Inside the anonymous class, add:

* `@Override public void initialize()`

In `initialize()`, we need to set the two suppliers that `periodic()` already uses:
* `stableRPMSupplier` — what RPM we'll consider “stable”
* `motorVoltageSupplier` — the voltage we want to apply each loop

Write:

```
        @Override
        public void initialize() {
            stableRPMSupplier = () -> rpm.getAsDouble();
            motorVoltageSupplier = () -> {
                basicPID.setSetPoint(rpm.getAsDouble());
                double correction = basicPID.calculate(getMeasuredRPM());
                return correction + kS + kV * rpm.getAsDouble();
            };
        }
```


A few important notes:

* We are *not* directly spinning the motor in this command.
  * The command only supplies the desired voltage through `motorVoltageSupplier`.
  * `periodic()` will read that supplier and actually call `flywheelMotor.setPower(...)`.

* The voltage expression has three parts:
  1. `correction` from the PID (to fix error)
  2. `kS` (to overcome friction / constant torque)
  3. `kV * rpm` (the main speed-vs-voltage relationship)

* We call `basicPID.setSetPoint(...)` every time.
  * That's fine — it keeps the PID target synchronized with whatever `rpm` is currently supplying.

## Override isFinished()
The caller decides when to stop by providing a `BooleanSupplier`.

Add:

```
        @Override
        public boolean isFinished() {
            return isFinished.getAsBoolean();
        }
```

That's it.  When this command ends (or is interrupted), the default command (`cmdStop`) will take over and stop the flywheel.

# Add cmdSetIPS

Many of the speeds we care about are really about the **surface velocity** of the flywheel.  That's because the ball touches the flywheel surface, not the motor shaft.

So we'll accept inches/second (IPS) and convert to RPM.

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

And that's exactly what we are doing.

# Compare your code

Compare what you wrote against my example:

[FlywheelSubsystem.java](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/23-Add-cmdSetRPM-and-cmdSetIPS/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java)

