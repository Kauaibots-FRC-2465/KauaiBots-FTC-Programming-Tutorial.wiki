We're going to add a few "wait" commands to the FlywheelSubsystem.  These commands don't spin the flywheel themselves — they just wait for certain flywheel conditions to become true, so higher-level commands can sequence launches reliably.

Students are responsible for adding any imports needed.

# Add wait commands to FlywheelSubsystem.java

Most of these are straightforward "wait until this condition is true" commands.  You can implement them using either `InstantCommand` / `WaitUntilCommand` or our `OverrideCommand` helper.  Follow the method names and parameter lists shown in the final code so your other subsystems can call them consistently.

The one we're going to focus on is `cmdWaitLaunchEnd`, because it has a little more internal logic.

## Add the simple helper commands (left to you)
Add these methods near the bottom of `FlywheelSubsystem`:

* `public Command resetStabilityTolerance()`
* `public Command setStabilityTolerance(double stabilityTolerance)`
* `public Command cmdWaitUntilStable()`
* `public Command cmdWaitLaunchStart(double rpm, double triggerDelta)`

Guidance:
* `resetStabilityTolerance()` should set `this.stabilityTolerance` back to `60`.
* `setStabilityTolerance(stabilityTolerance)` should store the passed value into `this.stabilityTolerance`.
* `cmdWaitUntilStable()` should end once `isStable` is true.
* `cmdWaitLaunchStart(rpm, triggerDelta)` should end once the measured RPM drops to (or below) `rpm - triggerDelta`.

Compare against the final file when you're done.

## Write cmdWaitLaunchEnd

During a launch, the flywheel RPM drops sharply when the ball contacts the wheel (that's launch start).  After the ball leaves, the flywheel begins to recover and RPM starts rising again.  We want a command that waits until we've seen "enough recovery" so the next step in our launch sequence is reliable.

We're going to count how many update cycles we've seen the RPM rising (or we've already become stable again).  Once that count reaches a threshold, we end the command.

### Add the method shell
Add a new method:

cpp
Copy code
public Command cmdWaitLaunchEnd (int minimumRiseCount) {
    return new OverrideCommand() {
    };
}
markdown
Copy code

This command doesn't need to "require" the subsystem, because it's only watching sensor state (it doesn't change motor power).

### Add anonymous-class member variables
Inside the anonymous class, add:

* A `double lastVelocity;` to remember the previous cycle's measured RPM
* An `int launchVelocityRiseCount;` to count how many times we saw recovery

### Override initialize()
Override `initialize()` and reset the variables so the command can be reused.

* Set `lastVelocity` to the current RPM (use `getMeasuredRPM()`)
* Set `launchVelocityRiseCount` to `0`

### Override execute()
Override `execute()` and do one update cycle of the "recovery counter".

* Read the current RPM into a local `double measuredRPM`
* If either:
  * the RPM is rising (current RPM > last RPM), OR
  * the flywheel is already stable (`isStable` is true)
  then increment `launchVelocityRiseCount`.

* Finally, store `measuredRPM` into `lastVelocity` so the next cycle can compare to it.

### Override isFinished()
Override `isFinished()` so the command ends once we've seen enough recovery:

* return true when `launchVelocityRiseCount >= minimumRiseCount`

That's it.  Compare what you wrote against the final code for this lesson.