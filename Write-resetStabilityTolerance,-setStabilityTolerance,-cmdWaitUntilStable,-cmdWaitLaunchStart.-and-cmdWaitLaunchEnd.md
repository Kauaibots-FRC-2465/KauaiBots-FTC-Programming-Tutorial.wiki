We're going to add a few "wait" commands to the FlywheelSubsystem.  These commands don't spin the flywheel themselves — they just wait for certain flywheel conditions to become true, or set variables, so higher-level commands can sequence launches reliably.  Because of that, they should not require the subsystem so they don't cancel other subsystem commands that do.  Most of these are straightforward, and you can implement them using either `InstantCommand` / `WaitUntilCommand`.  

# Add these simple helper Commands on your own at the bottom of the class:

* `Command resetStabilityTolerance()` that sets `this.stabilityTolerance` back to `60`.
* `Command setStabilityTolerance(double stabilityTolerance)` that stores the passed value into `this.stabilityTolerance`
* `Command cmdWaitUntilStable()` that ends once `isStable` is true.
* `Command cmdWaitLaunchStart(double rpm, double triggerDelta)` that ends once the measured RPM drops to (or below) `rpm - triggerDelta`.

We're going to go into a little more detail for the last Command, `cmdWaitLaunchEnd`

# Write cmdWaitLaunchEnd

During a launch, the flywheel RPM drops sharply when the ball contacts the wheel (that's launch start).  After the ball leaves, the flywheel begins to recover and RPM starts rising again.  We want a command that waits until we've seen "enough recovery" to be sure the ball is no longer in the launcher and we can begin to reload the launcher.

To do this, we're going to count how many update cycles we've seen the RPM rising.  We'll also count a cycle as rising if the subsystem reports the flywheel is stable, because light weight flywheels and low mass projectiles might not require a long enough recovery time to trigger the threshold.  Once the threshold is reached, we'll end the command.

* Add a new method:
```
public Command cmdWaitLaunchEnd (int minimumRiseCount) {
    return new OverrideCommand() {
    };
}
```

Again, this command doesn't need to "require" the subsystem, because it's only watching sensor state (it doesn't change motor power).  

* Inside the anonymous class, add:
  * A `double lastVelocity;` to remember the previous cycle's measured RPM
  * An `int launchVelocityRiseCount;` to count how many times we saw recovery
* Override `initialize()` and reset the variables so the command can be reused.
  * Set `lastVelocity` to the current RPM (use `getMeasuredRPM()`)
  * Set `launchVelocityRiseCount` to `0`
* Override `execute()` and do one update cycle of the "recovery counter".
  * Read the current RPM into a local `double measuredRPM`
  * Increment `launchVelocityRiseCount` if either:
    * the RPM is rising (current RPM > last RPM), OR
    * the flywheel is already stable (`isStable` is true)
* Store `measuredRPM` into `lastVelocity` so the next cycle can compare to it.
* Override isFinished() so the command ends once launchVelocityRiseCount is at least equal to minimumRiseCount

Compare what you wrote [against the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/28-Write-resetStabilityTolerance%2C-setStabilityTolerance%2C-cmdWaitUntilStable%2C-cmdWaitLaunchStart.-and-cmdWaitLaunchEnd/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/subsystems/FlywheelSubsystem.java)