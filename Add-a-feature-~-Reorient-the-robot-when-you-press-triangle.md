SolversLib and FRC's WPILib both offer classes to handle controllers that also integrate with Commands.

In SolversLib, there are two important classes for controllers: [`GamepadEx`](https://docs.seattlesolvers.com/features/gamepad-extensions#gamepadex) and [`GamepadButton`](https://docs.seattlesolvers.com/command-base/command-system/binding-commands-to-triggers).  `GamepadEx` encapsulates the entire controller.  There are related classes you can read about that aren't command-aware.  `GamepadButton` lets you pick out a single button from a `GamepadEx` and execute commands directly from it.  Let's add a `GamepadEx` for the driver's controller, and a `GamepadButton` for the triangle/Y button.

# Add a `GamepadEx` for gamepad1 and `GamepadButton` for its Y button
* Below `private PedroPathingSubsystem pps;` write:
```
    private GamepadEx driverGamepad;
    private GamepadButton reorientButton;
```
This adds variables to hold the objects we are going to make.
* Below `pps = new PedroPathingSubsystem(hardwareMap);` write:
```
        driverGamepad = new GamepadEx(gamepad1);
        reorientButton = new GamepadButton(driverGamepad, GamepadKeys.Button.Y);
```
And now we've populated them with references to actual objects.

# Create an instance of cmdSetFieldForwardDirection
Below `Command goFieldOriented...` write:
```
        Command reorient = pps.cmdSetFieldForwardDirection();
```

# Reset the field orientation when reorientButton has been pressed
* Below  `pps.setDefaultCommand(goFieldOriented);` write:
```
        reorientButton.whenPressed(reorient);
``` 
Now every time you press the reorient button, cmdSetFieldForwardDirection will be executed.

Deploy and run your robot.

I hope you are beginning to see the power of command-based robots!

[My file for comparison.](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/16-Add-a-feature-Recorient-the-robot-when-you-press-triangle/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTeleop.java)