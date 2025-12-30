In this lesson we’re going to build a quick “launch detection test” inside DecodeTuning.  We already wrote the flywheel-side commands that detect stability, launch start, and launch end.  Now we need an OpMode that can run those commands and print timestamps so we can see if our detection logic works.

Students are responsible for adding any imports needed.

# Modify DecodeTuning.java

## Add a new button to trigger the test
We want a button that runs our launch detection sequence without interfering with the existing tuning controls.

* Add a new member variable:
cpp
Copy code
private GamepadButton testLaunchDetectionButton;
css
Copy code

* In `initialize()`, create the button.  Use the left bumper:
ini
Copy code
    testLaunchDetectionButton = new GamepadButton(driverGamepad, GamepadKeys.Button.LEFT_BUMPER);
vbnet
Copy code

## Create a small logging command
We’re going to print messages into logcat at key moments.  We want these messages to be written by commands so we can insert them into a command sequence.

* Add a new helper method at the bottom of the class:
pgsql
Copy code
public Command cmdLog (String info) {
    return new InstantCommand(()-> Log.i("FTC20311", info));
}
sql
Copy code

This returns a command that logs a single message and ends immediately.

## Create the commands used for the test
Normally, `cmdWaitLaunchStart` and `cmdWaitLaunchEnd` are meant to run while you are actually firing.  At the moment we don’t have firing logic yet, so we need to simulate the “we’re already running” part of the sequence.

If we start watching for launch immediately after scheduling a spin-up, the flywheel RPM hasn’t had time to become clean and stable.  The velocity signal is noisy, and right at startup that noise alone can cause:
* `cmdWaitLaunchStart(...)` to trigger early (it sees a dip), and then
* `cmdWaitLaunchEnd(...)` to trigger early (it sees a rise)

So we insert a short delay before we start watching the “launch” conditions.  This delay is not for “convenience” — it is required to prevent false triggers when used without real firing logic.

### Create a command that keeps the flywheel spinning
* Create a command named `launch` that spins the flywheel at 1500 RPM and never ends:
rust
Copy code
    Command launch = fs.cmdSetRPM(()->1500, ()->false);
markdown
Copy code

### Create the detection sequence
* Create a command named `detectLaunch` that performs our detection sequence:
  * Wait long enough for the flywheel’s measured velocity to stop immediately triggering the launch logic
  * Wait until the flywheel is stable
  * Log “stable”
  * Wait for launch start (drop by at least 200 RPM from 1500)
  * Log “launch started”
  * Wait for launch end (recovery for 5 cycles)
  * Log “launch ended”

Write:
pgsql
Copy code
    Command detectLaunch =
        new WaitCommand(50).andThen(
        fs.cmdWaitUntilStable(),
        cmdLog("Stable "+System.nanoTime()),
        fs.cmdWaitLaunchStart(1500, 200),
        cmdLog("Launch started at "+System.nanoTime()),
        fs.cmdWaitLaunchEnd(5),
        cmdLog("Launch ended at "+System.nanoTime()));
vbnet
Copy code

Notes:
* `WaitCommand(50)` is here to avoid false triggers caused by startup measurement noise, since we don’t have real firing logic yet.
* `System.nanoTime()` gives a high-resolution timestamp.  We’re not doing math with it yet — we just want to see ordering and rough timing.
* `.andThen(...)` runs the listed commands in order.

## Bind the test button
We want to spin the flywheel while we run the detection sequence, but we want the whole thing to stop once detection finishes.  This is exactly what `raceWith(...)` is for: it runs both commands at the same time and ends the combined command when either one ends.

* Bind left bumper so it runs the flywheel spin command “raced” with the detection sequence:
less
Copy code
    testLaunchDetectionButton.whenPressed(launch.raceWith(detectLaunch));
kotlin
Copy code

Now deploy and run DecodeTuning.
1) Press left bumper to start the test.
2) Launch a ball by hand (or by running your feeder subsystem if you already have it).
3) Watch logcat for:
   * Stable ...
   * Launch started at ...
   * Launch ended at ...

Compare your file to the final code for this lesson.