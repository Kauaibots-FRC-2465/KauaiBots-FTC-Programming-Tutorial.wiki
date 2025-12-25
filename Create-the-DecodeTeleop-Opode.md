Now it's time to finally write an OpMode that lets us drive the robot around.  All the hard work is behind us... and the code we now write will be clearer than more traditional robot programs.  All the complexity has been hidden away.  Let's use our new commands.

# Create the class DecodeTeleop
* Create a new Java Class called `DecodeTeleop` in the org.firstinspires.ftc.teamcode package and add it to git.
* Make it extend CommandOpMode (`extends CommandOpMode`)

# Make DecodeTeleop be an opmode
* Above the class declaration, add
```
@TeleOp(name = "2025 Decode TeleOp", group = "20311")
```
@TeleOp is called an annotation.  It's a part of the FTC library, and it's how the code knows to add your class as an opmode.  You can use any name you want, and it will show up grouped together with other OpModes that have the same group name.  In the current version of Driver Station, the group names aren't visible.

# Create a variable for the PedroPathingSubsystem
* Write:
```
private PedroPathingSubsystem pps;
```

# Override initialize
Every CommandOpMode you write must override `initialize()`.  Remember, the `@Override` annotation means you are replacing a method in the superclass with your own.  In this case, the override is required because the method is **abstract** in the superclass.  The method is called when you **INIT** the OpMode.   Write:
```
    @Override
    public void initialize() {
```

# Create the subsystem using the hardwareMap
The hardwareMap is automatically supplied to us by CommandOpMode.  We just need to pass it to subsystem constructors.  Write:
```
        pps = new PedroPathingSubsystem(hardwareMap);
```

# Set the field-oriented direction by creating and immediately scheduling a command to do so. 
A command is a class, and when you call one of the command methods we wrote, you are getting a Command object back.  Normally you would save an object for reuse later, but in this case we don't need to reuse the command, so we can just use it right away, and then forget about it.
```
        pps.cmdSetFieldForwardDirection(0).schedule();
```
`pps.cmdSetFieldForwardDirection(0)` creates the command, and `.schedule()` schedules the command with the Command Scheduler.  During scheduling, the Command Scheduler runs the command's `.initialize()` immediately, which in turn calls the lambda we supplied to `InstantCommand` in the subsystem.  It's a little different in FRC --- there it wouldn't run until the next robot loop.  In FRC, you might need to add an additional public method in the subsystem that _isn't_ command based if it's really necessary for it to run immediately and not 20ms later.  Of course, for a command like this, 20ms is nothing.  We could easily set field forward just a little later than right now.

# Set the default command for the PedroPathingSubsystem
Each subsystem can have a **default command**.  This is a command that is automatically run on the subsystem when no other command is being run.  In our case, in TeleOp mode, if we're not auto-parking, and we're not aiming, and we're not following a path, we want to have field-oriented drive.  So we'll set it as the default.

```
        pps.setDefaultCommand(
                pps.cmdGoFieldOriented(
                        () -> -gamepad1.left_stick_y,
                        () -> -gamepad1.left_stick_x,
                        () -> -gamepad1.right_stick_x,
                        true
                )
        );
```
pps is our PedroPathingSubsystem object, and setDefaultCommand sets the default command.  pps.cmdGoFieldOriented creates a new field-oriented drive command, and we have to pass in a lambda for forward, strafe, and turn, as well as say whether we should be in brake mode.  The three lambdas will be called by the command every loop to retrieve the current gamepad1 stick positions.

We've finished a simple OpMode.  Quick, right?

This is why command programming is so powerful.  We hide all the nasty details of how things work behind the scenes, and when we write the actual robot program, it's very easy to understand.  All we're doing is telling the robot to drive, and from where it should get its direction information.  This is called "declarative" programming, because we don't tell the robot _how to drive_, we just tell it _to drive_, and it does.

All the imperative programming has been hidden away in the subsystem, and it's not even very complicated.

Commands are able to repeatedly reuse the subsystem, and the OpMode can repeatedly make use of commands.

[Compare your code to mine](https://github.com/Kauaibots-FRC-2465/KauaiBots-FTC-Programming-Tutorial/blob/15-Create-the-decodeTeleOp/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/DecodeTeleop.java) to be sure it's right, then deploy it and try to drive!  Keep your finger ready to hit stop in case something goes wrong...  

Don't forget to press `Select + A` on the control pad to register your controller.