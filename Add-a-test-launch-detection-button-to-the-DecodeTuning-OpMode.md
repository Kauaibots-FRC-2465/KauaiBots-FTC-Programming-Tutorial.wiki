We don't yet have a `BallHandlingSubsystem` to handle our new flywheel subsystem, so we’re going to build a quick launch detection test inside `DecodeTuning`.  We already wrote the flywheel-side commands that detect stability, launch start, and launch end.  Now we just need to build a command to tie them all together so we can see if our detection logic works.

# Modify DecodeTuning.java

* Add a new `GamepadButton testLaunchDetectionButton` to the class.
* In `initialize()`, assign it to the `LEFT_BUMPER`

# Create a small logging command
Let's add the ability to quickly print debug messages.  At the bottom of the class, add this command:

```
public Command cmdLog (String info) {
    return new InstantCommand(()-> Log.i("FTC20311", info));
}
```

# Create a `launch` command that spins the flywheel at 1500 RPM.
```
    Command launch = fs.cmdSetRPM(()->1500, ()->false);
```

# Create a `detectLaunch` Command

Normally, `cmdWaitLaunchStart` and `cmdWaitLaunchEnd` are meant to run at the moment you decide to launch an object.  In that case, the flywheel is already spinning and you provide `cmdWaitLaunchStart`.  At the moment we don’t have firing logic yet, so we need to insert a small delay before running these commands, so they don't false trigger from the `isStable` already being true while stopped.

We want our command to:
  * Wait 50ms, just long enough for the flywheel's `isStable` flag to turn false
  * run `cmdWaitUntilStable`
  * Log “stable”
  * run `cmdWaitLaunchStart` expecting a 200 RPM drop from 1500 rpm
  * Log “launch started”
  * Wait for launch end (5 cycles of rise)
  * Log “launch ended”

We'll use function composition to do this.  Write:
```
    Command detectLaunch =
        new WaitCommand(50).andThen(
        fs.cmdWaitUntilStable(),
        cmdLog("Stable "+System.nanoTime()),
        fs.cmdWaitLaunchStart(1500, 200),
        cmdLog("Launch started at "+System.nanoTime()),
        fs.cmdWaitLaunchEnd(5),
        cmdLog("Launch ended at "+System.nanoTime()));
```
`cmd1.andThen(cmd2, cmd3, ...);` is the same as writing `new SequentialCommandGroup(cmd1, cmd2, cmd3 ...);`  Each command will be scheduled when the previous command finishes.

# Bind `testLaunchDetectionButton` so it runs a **race** between the flywheel spin command and the detection sequence
We want to spin the flywheel while we run the detection sequence, but we want the whole thing to stop once detection finishes.  This is exactly what `raceWith(...)` is for: it runs both commands at the same time, but as soon as one command ends, the other is canceled.  We can't include `launch` in our `.andThen()` sequence, because it never ends and we'd never even start `detectLaunch`.  `raceWith` will stop `launch` once `detectLaunch` has completed.  There is a related `.alongWith()` that doesn't cancel the slower Command.

* write:
```
        testLaunchDetectionButton.whenPressed(launch.raceWith(detectLaunch));
```

We could have written this as one very long command, but it would have been hard to read.  It's better to break up your commands into named pieces so you don't end up with a "rats' nest" of commands.  That would have looked like this:

```
        testLaunchDetectionButton.whenPressed(
                fs.cmdSetRPM(()->1500, ()->false).raceWith(
                    new WaitCommand(50).andThen(
                    fs.cmdWaitUntilStable(),
                    cmdLog("Stable "+System.nanoTime()),
                    fs.cmdWaitLaunchStart(1500, 200),
                    cmdLog("Launch started at "+System.nanoTime()),
                    fs.cmdWaitLaunchEnd(5),
                    cmdLog("Launch ended at "+System.nanoTime()))
                ));
```

Now deploy and run `DecodeTuning`.
1. Preload a ball so it's not quite touching the launcher
2. Press left bumper to start the test.
3. Run the injection wheel forward by hand carefully so as not to get your hand caught in the flywheel
4. Watch logcat for:
   * Stable ...
   * Launch started at ...
   * Launch ended at ...

[Compare your file to the final code for this lesson.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/29-Add-a-test-launch-detection-button-to-the-DecodeTuning-OpMode/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTuning.java)
