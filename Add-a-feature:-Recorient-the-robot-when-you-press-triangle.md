FTCLib and FRC's WPULib both offers classes to handle controllers that also integrate with Commands.

In FTCLib, there are two important classes: [`GamepadEx`](https://docs.ftclib.org/ftclib/features/gamepad-extensions?q=gamepadbutton) and [`GamepadButton`](https://docs.ftclib.org/ftclib/command-base/command-system/binding-commands-to-triggers).  `GamepadEx` encapsulates the entire controller.  There are related classes you can read about that aren't command-centric.  `GamepadButton` lets you pick out a single button from a `GamepadEx` and execute commands directly from it.  Let's add a `GamepadEx` for the driver's controller, and a `GamepadButton` for the trangle/Y button.

# Add a `GamepadEx` for gamepad1 and `GamepadButton` for its Y button
* Below `PedroPathingSubsystem pps;` write:
```
    private GamepadEx driverGamepad = new GamepadEx(gamepad1);
    private GamepadButton reorientButton = new GamepadButton(driverGamepad, GamepadKeys.Button.Y);
```

# Reset the field orentation when reorientButton has been pressed

* Below  `pps.setDefaultCommand(`_<several lines of stuff>_`);` write:
```
        reorientButton.whenPressed(pps.cmdSetFieldForwardDirection());
``` 

