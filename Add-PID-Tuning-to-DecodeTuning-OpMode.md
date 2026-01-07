In the last lesson we created a `DecodeTuning` OpMode that can find motor constants and stop the flywheel.  Now we're going to add a simple tuning workflow:

* Hold a button to run a tuning command at a target RPM and watch telemetry
* Press d-pad buttons to increase and decrease the flywheel PID `P` term

# Modify DecodeTuning.java

## Add new `GamepadButtons`

We already have buttons for finding motor constants and stopping.  Now we need one to start/stop the tuning command while held, one to increase P, and one to decrease P

* Under the existing button member variable declaration for `stopButton`, add `private GamepadButton`s for `tuneButton`, `increasePButton, and `decreasePButton`.

* Under the existing assignment `stopButton = new GamepadButton`, add new assignments for each new button.  Use `SQUARE` (aka X) for `tuneButton` and `DPAD_UP`/`DPAD_DOWN` for  `increasePButton`/`decreasePButton`.

* Under the existing `stopButton.whenPressed` binding, add new bindings for `.whenHeld(fs.cmdTuneWithTelemetry(1500d))`, `.whenPressed(fs.cmdIncreaseP())`, and `.whenPressed(fs.cmdDecreaseP())`

`whenHeld(...)` schedules the command while you keep the button held down and cancels it when you release the button.  That makes it a convenient way to "try tuning for a moment" without needing to press the stop button.  There's a similarly named `whileHeld(...)`  The difference is that if the command ends on its own, `whileHeld` will reschedule it, whereas `whenHeld` will not.  Both will interrupt the command when the button is released.

# Test the code

1. Deploy and run `2025 Decode Tuning`.
1. Press `CROSS` to run to find the kS and kV constants.  We already did this, but doing this will also set a sane guess for P.  Otherwise, P would be 0, and impossible to adjust without manually putting a guess in the code. 
1. Connect to the robot via Wi-Fi and ADB
1. Open [Panels](http://192.168.43.1:8001).
1. Make a new screen (use the hamburger menu at the upper right), and add 3 graph panels.
1. Momentarily hold `SQUARE`/`X` to run the tuning command briefly in order to send telemetry to Panels.
1. Variables should populate in the 3 graph panels.  Select both `getMeasuredRPM` and `stableRPM` in one, `pidP` in another, and `stableCount` in the third.
1. Hold `SQUARE`/`X` and observe the behavior of the measured RPM as you adjust P with D-pad up and down.  If you make P too high, the measured rpm graph will start to become very noisy, and you will hear the chain "fighting" itself as it oscillates around the desired velocity.  If you make P too low, it will not run at the right speed.
1. Select a P that is high but doesn't cause noise and add it to the code.

You should end up with something close to 

```
    private double pidP = 0.02;
```