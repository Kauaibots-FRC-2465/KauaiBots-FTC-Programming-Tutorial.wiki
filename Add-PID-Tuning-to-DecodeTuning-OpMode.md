In the last lesson we created a `DecodeTuning` OpMode that can find motor constants and stop the flywheel.  Now we're going to add a simple tuning workflow:

* Hold a button to run a tuning command at a target RPM and watch telemetry
* Press buttons to increase and decrease the flywheel PID P term

# Modify DecodeTuning.java

## Add new GamepadButtons

We already have buttons for finding motor constants and stopping.  Now we need three more:
* One to start/stop the tuning command while held
* One to increase P
* One to decrease P

* Under the existing button member variables (`findMotorConstantsButton` and `stopButton`), add three more:

```
private GamepadButton tuneButton;
private GamepadButton increasePButton;
private GamepadButton decreasePButton;
```

## Create the new buttons in initialize()

We want all of these on the driver's controller (`gamepad1`), so we'll create them using `driverGamepad`.

* Just below the `stopButton = ...` line, add:
```
    tuneButton = new GamepadButton(driverGamepad, GamepadKeys.Button.SQUARE); // aka X
    increasePButton = new GamepadButton(driverGamepad, GamepadKeys.Button.DPAD_UP);
    decreasePButton = new GamepadButton(driverGamepad, GamepadKeys.Button.DPAD_DOWN);
```

## Bind the buttons to FlywheelSubsystem commands

We already bind:
* `findMotorConstantsButton` to `cmdFindMotorConstants()`
* `stopButton` to `cmdStop()`

Now add three more bindings:
* Holding the tune button should run a tuning command at a target RPM
* Pressing dpad up/down should adjust the PID P term

* After the `stopButton.whenPressed(fs.cmdStop());` line, add:

```
    tuneButton.whenHeld(fs.cmdTuneWithTelemetry(1500d));
    increasePButton.whenPressed(fs.cmdIncreaseP());
    decreasePButton.whenPressed(fs.cmdDecreaseP());
```

`whenHeld(...)` schedules the command while you keep the button held down, and cancels it when you release the button.  That makes it a convenient way to "try tuning for a moment" without needing another stop button.

# Test the code

1. Deploy and run `2025 Decode Tuning`.
2. Press Circle/B to make sure the flywheel is stopped.
3. Hold Square/X to run the tuning command at 1500 RPM.
4. While holding Square/X, press dpad up/down to adjust P and watch how the flywheel responds.
5. Release Square/X to stop the tuning command.  Press Circle/B any time for a hard stop.

Compare your file to the expected result.
