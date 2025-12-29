Earlier we set our default command to `cmdIdle`.  Now we have what we need to write it.  Default commands must require the subsystem and are not allowed to end, so we can't just use an InstantCommand.  We need a command that has an `initialize()`, but also returns false to isFinished().  Our new OverrideCommand is able to do just that.

* Add a new public Command `cmdIdle`
```
    public Command cmdIdle() {
        return new OverrideCommand(this) {
            
        };
    }
```
* Add an `@Override` for `public void initialize()`
* Inside initialize, set `motorVoltageSupplier` to `idle`

[Compare your code to mine.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/21-Create-cmdIdle/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java)